---
name: add-telegram-threads-autoderegister
description: Automatically deregister Telegram forum thread groups when their topic is deleted. Runs a periodic sync that probes each registered thread-scoped JID and cleans up the group, its scheduled tasks, and its folder when the topic is gone. Does nothing for closed or archived topics. Requires Telegram channel with forum thread support (use /add-telegram then apply the telegram-threads branch). Triggers on "auto-deregister threads", "cleanup deleted topics", "telegram thread cleanup".
---

# Add Auto-Deregister Telegram Threads

This skill adds a periodic cleanup that detects when a registered Telegram forum thread topic has been deleted and automatically deregisters the group, cancels its scheduled tasks, and deletes its folder.

Topics that are merely **closed or archived** are left alone — only hard deletions trigger cleanup.

**Prerequisite**: The Telegram channel must be set up with forum thread support. The `TelegramChannel` class in `src/channels/telegram.ts` must already have a `topicNames` map and `forum_topic_created`/`forum_topic_edited` listeners. If those are not present, apply the telegram-threads changes first.

**Note**: This skill is independent of `/add-telegram-threads-autoregistration`. The two can be applied together or separately.

## How It Works

- Telegram Bot API does not send a `forum_topic_deleted` event, so deletion cannot be detected reactively
- Instead, `TelegramChannel` implements `syncGroups`, which NanoClaw calls on a recurring schedule (default: every 10 minutes) and on forced syncs
- `syncGroups` iterates over all registered groups in the snapshot provided by `registeredGroups()`, filters to thread-scoped JIDs (`tg:<chatId>:<threadId>`), and probes each one using `sendChatAction('typing')` — the lightest non-destructive API call that references a `message_thread_id`
- A deleted topic returns a Telegram 400 error containing "thread not found"; a closed topic returns success (chat actions are still accepted on closed topics)
- To avoid false positives during an in-session close, `forum_topic_closed` / `forum_topic_reopened` events are tracked in a `closedTopics` set and those threads are skipped
- On confirmed deletion, the group is fully cleaned up: scheduled tasks cancelled, DB entry removed, in-memory state cleared, and group folder deleted

## Implementation

### Step 1: Add `deregisterGroup` callback to `ChannelOpts`

Read `src/channels/registry.ts`. The `ChannelOpts` interface currently has:

```typescript
onMessage: OnInboundMessage;
onChatMetadata: OnChatMetadata;
registeredGroups: () => Record<string, RegisteredGroup>;
```

Add the optional callback (and import `RegisteredGroup` from `../types.js` if not already imported):

```typescript
deregisterGroup?: (jid: string) => void;
```

### Step 2: Add `deleteRegisteredGroup` to `src/db.ts`

Read `src/db.ts`. Find `setRegisteredGroup` and add the inverse immediately after it:

```typescript
export function deleteRegisteredGroup(jid: string): void {
  db.prepare('DELETE FROM registered_groups WHERE jid = ?').run(jid);
}
```

### Step 3: Implement `deregisterGroup` in `src/index.ts`

Read `src/index.ts` in full before making changes.

#### 3a. Add missing imports

In the import block from `./db.js`, add `deleteRegisteredGroup`, `getTasksForGroup`, and `deleteTask` alongside the existing DB imports.

#### 3b. Add the `deregisterGroup` function

Add this function near the `registerGroup` function (or at the end of the functions block if `registerGroup` is not present):

```typescript
function deregisterGroup(jid: string): void {
  const group = registeredGroups[jid];
  if (!group) return;

  // Cancel all scheduled tasks for this group
  const tasks = getTasksForGroup(group.folder);
  for (const task of tasks) {
    deleteTask(task.id);
  }

  // Remove from DB and in-memory state
  deleteRegisteredGroup(jid);
  delete registeredGroups[jid];

  // Delete group folder
  const groupDir = resolveGroupFolderPath(group.folder);
  try {
    fs.rmSync(groupDir, { recursive: true, force: true });
  } catch (err) {
    logger.warn(
      { jid, groupDir, err },
      'Failed to delete group folder during deregistration',
    );
  }

  logger.info({ jid, folder: group.folder }, 'Auto-deregistered thread group');
}
```

#### 3c. Wire `deregisterGroup` into `channelOpts`

Find where `channelOpts` is constructed and add:

```typescript
deregisterGroup,
```

### Step 4: Update `TelegramChannel`

Read `src/channels/telegram.ts` in full before making any changes.

#### 4a. Add `GrammyError` to the grammy import

```typescript
import { Api, Bot, GrammyError } from 'grammy';
```

#### 4b. Add `deregisterGroup` to `TelegramChannelOpts`

```typescript
deregisterGroup?: (jid: string) => void;
```

#### 4c. Add instance fields for tracking

In `TelegramChannel`, alongside the existing `topicNames` field, add:

```typescript
private closedTopics = new Set<string>(); // `${chatId}:${threadId}` keys for topics observed as closed
private lastTopicSync = 0;
private readonly TOPIC_SYNC_INTERVAL_MS = 10 * 60 * 1000; // 10 minutes
```

#### 4d. Listen for close and reopen events

In the `connect()` method, alongside the existing `forum_topic_created` and `forum_topic_edited` listeners, add:

```typescript
this.bot.on('message:forum_topic_closed', (ctx) => {
  const threadId = ctx.message.message_thread_id;
  if (threadId) this.closedTopics.add(`${ctx.chat.id}:${threadId}`);
});
this.bot.on('message:forum_topic_reopened', (ctx) => {
  const threadId = ctx.message.message_thread_id;
  if (threadId) this.closedTopics.delete(`${ctx.chat.id}:${threadId}`);
});
```

#### 4e. Add the `syncGroups` method

Add this public method to `TelegramChannel`. It satisfies the `syncGroups?(force: boolean): Promise<void>` signature on the `Channel` interface.

```typescript
async syncGroups(force: boolean): Promise<void> {
  if (!this.bot || !this.opts.deregisterGroup) return;
  const now = Date.now();
  if (!force && now - this.lastTopicSync < this.TOPIC_SYNC_INTERVAL_MS) return;
  this.lastTopicSync = now;

  const groups = this.opts.registeredGroups();
  for (const jid of Object.keys(groups)) {
    // Only check thread-scoped JIDs: tg:<chatId>:<threadId>
    const match = jid.match(/^tg:(-?\d+):(\d+)$/);
    if (!match) continue;
    const [, chatId, threadIdStr] = match;
    const threadId = Number(threadIdStr);
    const topicKey = `${chatId}:${threadId}`;

    // Closed topics are not deleted — leave them alone
    if (this.closedTopics.has(topicKey)) continue;

    try {
      await this.bot.api.sendChatAction(chatId, 'typing', {
        message_thread_id: threadId,
      });
    } catch (err: unknown) {
      if (
        err instanceof GrammyError &&
        err.error_code === 400 &&
        (err.description.toLowerCase().includes('thread not found') ||
          err.description.toLowerCase().includes('thread_not_found'))
      ) {
        this.topicNames.delete(topicKey);
        this.closedTopics.delete(topicKey);
        this.opts.deregisterGroup(jid);
        logger.info({ jid }, 'Auto-deregistered deleted Telegram thread');
      } else {
        logger.debug({ jid, err }, 'syncGroups: unexpected error probing thread');
      }
    }
  }
}
```

### Step 5: Build and restart

```bash
npm run build
# macOS:
launchctl unload ~/Library/LaunchAgents/com.nanoclaw.plist
launchctl load ~/Library/LaunchAgents/com.nanoclaw.plist
# Linux:
systemctl --user restart nanoclaw
```

### Step 6: Test

Tell the user:

> **Basic check**: After restarting, confirm NanoClaw starts without errors. The `syncGroups` method won't fire immediately — it waits for the first sync cycle.
>
> **Deletion test**: Register a forum thread group, then delete that topic in Telegram. Within 10 minutes (or restart NanoClaw to force a sync), the group should disappear from the registered groups list and its folder should be removed.
>
> Check logs: `grep "Auto-deregistered" logs/nanoclaw.log`
>
> **Closed topic test**: Close a forum topic (but don't delete it). Confirm it is **not** deregistered after the next sync.
>
> Check logs to verify: `grep "syncGroups" logs/nanoclaw.log` — you should see debug probes but no deregistration entries.

## Architecture Notes

- **No deletion event**: Telegram Bot API has no `forum_topic_deleted` service message. This skill uses polling instead of event-driven detection
- **Probe method**: `sendChatAction('typing', { message_thread_id })` is used as the probe. It is read-only from the user's perspective and has no visible side effects. A deleted topic returns 400; a closed topic returns success
- **Closed topic safety**: `closedTopics` is an in-memory set populated from `forum_topic_closed` events. It protects against false positives during a session. If NanoClaw restarts after a close event but before deletion, the closed state is lost — however, the probe still works correctly because closed topics accept chat actions
- **Sync frequency**: 10 minutes by default. Forced syncs (e.g. triggered by IPC) run immediately. Tune `TOPIC_SYNC_INTERVAL_MS` if needed
- **Destructive**: Deregistration deletes the group folder permanently, removing all group memory and logs. There is no undo
- **Compatible with auto-registration**: This skill can be combined with `/add-telegram-threads-autoregistration`. Apply both skills; they use separate callbacks (`registerGroup` vs `deregisterGroup`) and do not conflict

## Removal

To remove auto-deregister support:

1. Remove the `syncGroups` method from `TelegramChannel`
2. Remove the `forum_topic_closed` / `forum_topic_reopened` listeners from `connect()`
3. Remove the `closedTopics`, `lastTopicSync`, and `TOPIC_SYNC_INTERVAL_MS` fields from `TelegramChannel`
4. Remove `deregisterGroup?` from `TelegramChannelOpts`
5. Remove `deregisterGroup?` from `ChannelOpts` in `src/channels/registry.ts` (only if no other channel uses it)
6. Remove the `deregisterGroup` function from `src/index.ts`
7. Remove `deregisterGroup` from `channelOpts` in `src/index.ts`
8. Remove `deleteRegisteredGroup`, `getTasksForGroup`, and `deleteTask` from the `./db.js` imports in `src/index.ts` (only if not used elsewhere)
9. Remove `deleteRegisteredGroup` from `src/db.ts`
10. Rebuild and restart
