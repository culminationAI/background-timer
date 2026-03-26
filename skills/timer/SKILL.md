---
name: timer
description: This skill should be used when the user asks to "set a timer", "check in N seconds", "remind me later", "notify me when done", "/timer", or when the assistant needs to schedule a delayed check without blocking conversation. Also trigger when monitoring background processes like PrismaticChain executions.
argument-hint: "<seconds> <message>"
---

# Background Timer

Set a delayed notification without blocking conversation. Timer fires as a task notification after the specified delay.

## Usage

Parse arguments: first token = seconds (integer), remaining tokens = message.

Execute a single Bash tool call with `run_in_background: true`:

```bash
sleep <seconds> && echo "<message>"
```

The task notification delivers the message automatically when the timer fires.

## After Notification Arrives

Act on the message content. Common actions:
- **"check chain logs"** → read events.jsonl, run `prismatic status`
- **"verify tests passed"** → run pytest
- **"is build done"** → check process status with `ps aux`

## Examples

`/timer 60 check chain logs for storage-refactor`
→ Run: `sleep 60 && echo "check chain logs for storage-refactor"` with `run_in_background: true`

`/timer 30 verify tests passed`
→ Run: `sleep 30 && echo "verify tests passed"` with `run_in_background: true`

`/timer 120 is the deploy done`
→ Run: `sleep 120 && echo "is the deploy done"` with `run_in_background: true`

## Important

- Always set `run_in_background: true` — never block conversation with sleep
- Keep bash command simple — just `sleep N && echo message`
- Multiple timers can run simultaneously
- After receiving notification, perform the action described in the message
