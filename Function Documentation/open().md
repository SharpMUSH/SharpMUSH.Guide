# open()
<!-- since: 0.9.0 -->
`open(<exit name>[, <destination>[, <source>[, <dbref>]]])`

  This function attempts to open an exit named `<exit name>`. The exit will be opened in the room `<source>`, if given, or the caller's current location if no `<source>` is specified.

  If a `<destination>` is given, it will attempt to link the exit to `<destination>` after opening it.

  Wizards and objects with the PICK_DBREFS power can specify an unused dbref for the new exit.

  It returns the dbref of the newly created exit, or #-1 on error.


::: seealso
- [@open]
- [@link]
- [DIG()]
- [LINK()]
- [CREATE()]
- [PCREATE()]
- [CLONE()]
:::

