
> Closing DIALACCT also closes the BBS's database engine, without asking

- **Closing DIALACCT closes `W32MKDE.EXE` too**, whichever program left it running, so the next BBS start finds a clean PC. The same happens after a save.
- **No more questions about it.** Version 1.1 asked before closing a leftover engine. Now it is simply done, and noted in `DIALACCT.LOG`.
- **A leftover engine no longer blocks opening, saving or restoring.** DIALACCT closes it and carries on.
- **Never under a BBS.** The engine stays while any BBS runs or another program uses it.

Tested with stand-ins for the engine, not with the real one yet.

