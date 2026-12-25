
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

