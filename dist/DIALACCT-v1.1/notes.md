
> A save no longer leaves the BBS's database engine running

- **Fixed: importing new accounts could leave `W32MKDE.EXE` running.** That is the BBS's Btrieve engine, which DIALACCT uses to add accounts. Left behind, it could keep `WGSUSR2.DAT` open, and the next BBS start could stop with Btrieve error 20. DIALACCT now closes the engine it started, also when the import fails. Looking and editing never started the engine.
- **Leftover engines.** If DIALACCT finds an engine that nothing uses, whatever started it, it offers to close it. It never does that while a BBS or another BBS program is running.
- **Patient opening.** Saving and restoring wait up to five seconds for a file that is just being let go.
- **One more check.** DIALACCT looks again for a running BBS right before it adds accounts.

Tested with a stand-in for the Btrieve engine: after every load, save, restore and failure, each `.DAT` file is free again. It has not been run with the real engine yet.

