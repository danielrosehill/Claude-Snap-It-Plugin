---
description: Take a "pre" BTRFS snapshot, run a command, then take a paired "post" snapshot.
allowed-tools: Bash, Read
---

Workflow:
1. Invoke `pre-change-snapshot` with description "before: $ARGUMENTS" — capture the returned snapshot ID as `$PRE_ID`.
2. Run the user's command: `$ARGUMENTS`.
3. Run `sudo snapper -c root create --type post --pre-number $PRE_ID -d "after: $ARGUMENTS"`.
4. Print both snapshot IDs and a `snapper -c root status $PRE_ID..0` summary so the user can review what changed.

If the user's command fails, still take the post-snapshot but flag the failure.
