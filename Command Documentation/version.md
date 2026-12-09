# version
<!-- since: 0.9.0 -->
`version`

Reports the game's name, its address if one is published, and the server version (the same lines [@version] prints). It works from the login screen, before you have connected.

A deliberate divergence: PennMUSH has no bare `version` at the login screen, only `@version` in-game. Crawlers and players arriving from MUX-family servers type it unprefixed, and it publishes nothing that `INFO` does not.


::: seealso
- [@version]
- [connect]
:::

