# DIALNOTE release notes

> A personal notebook for every caller, open from any prompt
>
> By Marc (Dialsoft) and Claude (Anthropic AI). Dial Notes 1.0 to 1.2 by Richard Iglar (Dialsoft).

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALNOTE\DIALNOTE.RLN.

## v4.0.2 (2026-12-26) The editor opens

> Writing or editing a note no longer locks up the caller

Fixed
- `/NOTE`, and **E** on the menu page, locked up the channel: the editor never
  came and no key was taken any more. The BBS locks the keyboard until the
  editor's screen has been sent, and Dial Notes forgot to send it. 4.0.1 has
  this fault.

Nothing else has changed. Notes and settings stay as they are.

## v4.0.1 (2026-12-25) Dial Notes for The Major BBS v10

> The 1997 notebook, written anew. No activation code, no trial period.

**Still the same**
- `/NOTE` writes a page, `/READ` shows it, `/ADD` adds a line, `/NOTELIST`
  lists the pages, `/NOTEHELP` explains it. A number picks the page: `/READ2`.
- Notes and settings of Dial Notes 1.x carry over by themselves. The old
  database is copied, never changed.

**New**
- A menu page with the caller's notebook: read, edit, add to and delete pages.
- Pages of 60 full lines as it comes, and up to 200.
- Any number of users can write at the same time. It used to be four.
- A page is locked while it is open in an editor, so staff and the user cannot
  overwrite each other's work.
- `/READ 2` works like `/READ2`. Staff can type `/READ2 Bob Smith`.
- A staff list of every page on the BBS. It marks pages whose account is gone.
- Staff can delete a whole notebook, after typing YES.
- The Audit Trail records when staff open or change another user's page. The
  help page tells users that the Sysop can read their notes.
- All settings on one screen. They work right away.
- Works in ANSI and in plain text.

**Fixed since 1.2**
- The size of a page could come out far smaller than the setting promised.
- Deleting the account "Bob" could go wrong when there was also a "Bob Smith",
  and leave notes behind.
- `/ADDRESS`, `/READER` and the like were taken for `/ADD` and `/READ`.
- The first character of a note could get lost when it was saved.
- After a command, the module the caller was in could get the wrong message
  file or database back.

**Fails safe**
- Checks its message file and database at startup. If something is wrong it
  stays off and says why in the Audit Trail, and the BBS runs on.

Tested on a simulated BBS (every screen, every fault listed above, the upgrade
from 1.x). It has not run on a real board yet.
