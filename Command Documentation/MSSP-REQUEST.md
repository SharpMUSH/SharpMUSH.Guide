# MSSP-REQUEST
<!-- since: 0.9.0 -->
`MSSP-REQUEST`

This socket command shows what the game reports to MUD crawlers and bots through the MUD Server Status Protocol (MSSP), as tab-separated `NAME<tab>value` lines between `MSSP-REPLY-START` and `MSSP-REPLY-END`. The MSSP telnet option sends the same report.

The server fills in what it knows: the game's name (`mud_name`), the players connected, when it started, its telnet ports (`port`, `ssl_port`, which the connection server sets; no TLS port while it has no TLS listener), its website (`mud_url`) and telnet over WebSocket at that address's `/telnet`, the codebase, and the protocols it speaks. It also reports `CREATED` as the year the world was created, `WIKI` as the portal's wiki at the website's `/wiki`, and adds `I3` to `INTERMUD` once the game has joined Intermud-3; a value set on the MSSP page is reported instead of the server's `CREATED` or `WIKI`. Everything else (description, genre, contact address, Discord, and so on) is the `mssp` configuration option, set from the portal's MSSP page under Configuration. A PennMUSH `mush.cnf` import carries over its `mssp name/value` lines.

A variable with several values repeats its name on one line per value, the default last. For the variables crawlers read, see https://tintin.mudhalla.net/protocols/mssp/


::: seealso
- [INFO]
:::

