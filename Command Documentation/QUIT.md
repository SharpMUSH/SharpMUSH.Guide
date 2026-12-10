# QUIT
<!-- since: 0.9.0 -->
`QUIT`

Log out and leave the game. Must be in all capitals.

Only the connection you type it on closes, and only that connection gets the goodbye message. Your character's other connections stay in the game and are told you partially disconnected, as they are after a LOGOUT, an @boot or a dropped connection. A browser tab that drops is told about once it has been gone ten seconds, while the server holds its session; it is not told again when the hold runs out.

```
> QUIT
```
Output: the goodbye message on this connection, and "You have partially disconnected." on each of your others.

