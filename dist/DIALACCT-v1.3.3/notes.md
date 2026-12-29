
> DIALACCT no longer makes the database engine ask "Client(s) active - Shutdown anyway ?"

- **No more boxes titled "Microkernel Database Engine".** DIALACCT asked the BBS's database engine to close after adding accounts and on exit. While the engine still counted a program as connected, it answered with a box each time. DIALACCT no longer asks. It waits for the engine to close by itself.
- **One button if the engine stays.** If it is still there 45 seconds after you close DIALACCT, you can close it with OK. DIALACCT offers this only while no BBS and no other program is using the database.

