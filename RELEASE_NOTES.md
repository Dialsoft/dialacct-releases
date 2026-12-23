# DIALACCT release notes

By Marc (Dialsoft) and Claude (Anthropic AI).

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
