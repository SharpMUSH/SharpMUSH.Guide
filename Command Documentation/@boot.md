# @boot
<!-- since: 0.9.0 -->
`@boot[/silent] <player>`<br>
`@boot/port[/silent] <descriptor number>`<br>
`@boot/me`

The first form of this command disconnects `<player>`'s most recent connection from the game.

The `/port` switch disconnects a particular descriptor (as shown under "Des" in the Wizard WHO, returned by lports() and ports(), etc).

If the `/silent` switch is given, the message telling `<player>` he was booted is suppressed.

The `/me` switch disconnects your own connections that have been idle for more than a minute. Your least idle connection always stays, so it is safe in a client's connect script.

Anyone may @boot their own connections. Only holders of `players.moderate` and those with the "boot" power can @boot other players, and each time they do it is recorded in the audit log.


::: seealso
- [QUIT]
- [LOGOUT]
- [Port]
:::

