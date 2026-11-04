---
name: moira-cleanup
description: Use when a task or session is ending, before a handoff or a session summary, or when the user asks to clean up the scratch, temporary or build folders left on disk ("fin de session", "fais le ménage", "nettoie mes dossiers temporaires"), on a machine where the moira CLI guards folder deletion.
---

# Cleaning up folders with moira

Scratch and build folders outlive the session that made them and can hold gigabytes. moira deletes a folder only through `moira rm`, and only while the caller's scope (the repository, or the session outside any repository) holds a valid right on it. Run every moira command from the session's working directory: the scope comes from it.

## 1. List

Run `moira ls`. After the `scope:` line comes one tab-separated line per folder: state, expiry (UTC), origin, scope, path.

- state `eligible`: deletable. `expired`: `moira rm` will refuse it. `revoked` lines are marks, not folders to delete.
- origin `mktemp` (made by `moira mktemp`), `hook` (a write moira observed), `grant` (given by the operator).

If no folder line follows the `scope:` line, tell the user there is nothing to clean up and stop.

Inside a repository the scope belongs to the repository, not to this session: every session working in it shares the scope, so the list can show folders that other sessions made and may still be using.

## 2. Decide, folder by folder

Delete a folder when this session made it and its content can be lost: `moira mktemp` scratch folders, build output (`target`, `node_modules`, `dist`, `build`), probes and experiments you made for yourself.

Keep it, with the reason, when:
- it holds the only copy of work, results or files the user asked for, even under a scratch or ignored path;
- the user said to keep it;
- this session did not make it: list it with its expiry so the user can decide;
- you are unsure. When the name does not tell what a folder holds, list its content before deciding.

## 3. Delete

Run `moira rm <dir> <dir> ...` with the paths exactly as `moira ls` printed them, leaving out `expired` folders. Never delete another way (`rm -r`, `Remove-Item -Recurse`, `rmdir /s`, a script): hooks refuse it, and it would bypass moira's checks and trash.

Read the result:
- exit 0: one line per folder, `trashed <path> as <id>` (in moira's trash, restorable) or `removed <path>` (deleted for good). Report which one each folder got.
- exit 1: `moira rm` refused before acting and removed NOTHING, not even the paths it did not complain about. Each refused path has a stderr line `moira: refused <path>: MOIRA-E-<CODE>: <reason>`. Run `moira rm` again with the paths that were not refused.
- any other non-zero exit: stop and report the stderr as printed.

## 4. Refusals

Leave a refused folder where it is and report it with its code. Do not try another way, and do not run `moira grant`, even when the message names it: `grant`, `forget`, `config accept`, `db init`, `clock reset`, `trash restore` and `trash adopt` belong to the operator at a console and are refused from a tool call. Tell the user what they can do instead: renew the right with `moira grant <dir>` at a console and ask you again, or delete the folder themselves.

## 5. Report

End with three lists, leaving out an empty one:

```
Removed: C:\Users\dev\AppData\Local\Temp\moira-5tq2 (trashed as 20260312-101500-01)
Kept: C:\src\app\out\coverage (the coverage report you asked for, only copy)
Not removed: C:\src\app\target-old (expired 2026-03-11T08:00:00Z, MOIRA-E-EXPIRED)
```

For the next scratch folder, use `TMP=$(moira mktemp --format posix)` in Bash: moira registers it, so a later cleanup can delete it.
