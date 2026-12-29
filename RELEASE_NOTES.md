# DIALACCT release notes

By Marc (Dialsoft) and Claude (Anthropic AI).

## v1.3.3 (2026-12-29) No more database engine popups

> DIALACCT no longer makes the database engine ask "Client(s) active - Shutdown anyway ?"

- **No more boxes titled "Microkernel Database Engine".** DIALACCT asked the BBS's database engine to close after adding accounts and on exit. While the engine still counted a program as connected, it answered with a box each time. DIALACCT no longer asks. It waits for the engine to close by itself.
- **One button if the engine stays.** If it is still there 45 seconds after you close DIALACCT, you can close it with OK. DIALACCT offers this only while no BBS and no other program is using the database.

## v1.3.2 (2026-12-24) Gives the engine time to close

> The database engine is asked to close and gets 45 seconds, instead of being forced after 2

- **DIALACCT no longer forces `W32MKDE.EXE` closed when you close DIALACCT.** Versions 1.2 and 1.3.1 did so after 2 seconds, but the engine can need about half a minute to finish, and cutting it off may be what keeps a BBS from starting afterward (Btrieve error 20). That is not proven. Now the engine is asked to go and DIALACCT waits up to 45 seconds in the background, with its window already gone.
- **It is forced only as a last resort**, after those 45 seconds: when it still has the account file after new accounts were added, or when it keeps DIALACCT from opening, saving or restoring and you choose OK.
- If the engine is still there after 45 seconds, a message says to wait a minute before you start the BBS.
- The manual now explains what to do about Btrieve error 20.

## v1.3.1 (2026-12-24) New installer

> A new installer and uninstaller, with the Dialsoft logo animation

- Every build now has a revision number of its own, such as 1.3.1. The last
  number goes up with each build, and the file name, the setup and uninstall
  windows, Windows Settings, the program and these notes all show it.
- **New installer.** It checks your folder as you type, finds the version you have, and says what to do next when it is done. Your settings and data are kept, as before.
- **Shortcuts.** A Dialsoft group in the Start menu, and a desktop shortcut if you want one.
- **New uninstaller.** It lists what goes and what stays. Your backups, log and settings always stay.
- **Listed in Windows Settings > Apps**, so you can remove it there too. For this, Setup now writes one registry entry.
- `DIALINST.LOG` in the DIALACCT folder records what Setup did.
- **The Dialsoft logo** opens the program and the new About window. A click or a key skips it, and it stays away when animations are off in Windows. Nothing else in the program has changed.

## v1.2 (2026-12-24) Takes the engine with it

> Closing DIALACCT also closes the BBS's database engine, without asking

- **Closing DIALACCT closes `W32MKDE.EXE` too**, whichever program left it running, so the next BBS start finds a clean PC. The same happens after a save.
- **No more questions about it.** Version 1.1 asked before closing a leftover engine. Now it is simply done, and noted in `DIALACCT.LOG`.
- **A leftover engine no longer blocks opening, saving or restoring.** DIALACCT closes it and carries on.
- **Never under a BBS.** The engine stays while any BBS runs or another program uses it.

Tested with stand-ins for the engine, not with the real one yet.

## v1.1 (2026-12-24) Leaves nothing open

> A save no longer leaves the BBS's database engine running

- **Fixed: importing new accounts could leave `W32MKDE.EXE` running.** That is the BBS's Btrieve engine, which DIALACCT uses to add accounts. Left behind, it could keep `WGSUSR2.DAT` open, and the next BBS start could stop with Btrieve error 20. DIALACCT now closes the engine it started, also when the import fails. Looking and editing never started the engine.
- **Leftover engines.** If DIALACCT finds an engine that nothing uses, whatever started it, it offers to close it. It never does that while a BBS or another BBS program is running.
- **Patient opening.** Saving and restoring wait up to five seconds for a file that is just being let go.
- **One more check.** DIALACCT looks again for a running BBS right before it adds accounts.

Tested with a stand-in for the Btrieve engine: after every load, save, restore and failure, each `.DAT` file is free again. It has not been run with the real engine yet.

## v1.0 (2026-12-23) First release

> Offline account viewer and editor: browse every account, find weak passwords, import and export

- **Account viewer.** Left and right arrow step from account to account. Each card shows last login, creation date, caller details, class, keys, status, credits, screen settings and anything worth knowing about the account.
- **Weak password check.** Finds missing, common, short, patterned, personal and shared passwords, passwords that are the User-ID, and hints that give the password away. Accounts that also have sysop power come first.
- **Search and lists.** Find text anywhere, or by `id:`, `name:`, `class:`, `key:`, `phone:`, `email:` or `pw:`. Lists for sysop power, not used lately, suspended, test names and more.
- **Editing.** Password, name, address, phone, birth date, sex, status, credits and screen settings. New random passwords, suspending and deletion tags work on many accounts at once.
- **Import and export.** CSV files that open in Excel. Every import is shown row by row before it is accepted.
- **Careful saving.** Refuses while the BBS runs, makes a backup, writes only the bytes that change, reads everything back, and can restore any backup.
- **Report.** An HTML and text report that never contains passwords, also from a command prompt with `/AUDIT`.

Good to know:

- Tested on made-up account files and Btrieve test databases, with a stand-in for the Btrieve engine. It has not been run on a live BBS yet, so keep a copy of `WGSUSR2.DAT` of your own before the first save.
- Classes and keys are shown but not changed. Use the BBS's own menus for those.
- Account files converted to SQLite by the replacement WBTRV32.DLL are not supported.
