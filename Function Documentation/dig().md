# dig()
<!-- since: 0.9.0 -->
`dig(<name>[, <exit to>[, <exit from>[, <room dbref>, <to dbref>, <from dbref>]]])`

  This function digs a room called `<name>`, and optionally opens and links `<exit to>` and `<exit from>`, like the normal @dig command. It returns the dbref number of the new room.

  Wizards and objects with the PICK_DBREFS power can supply optional fourth through sixth arguments to specify unused dbrefs for the new room and exits.


::: seealso
- [@dig]
- [OPEN()]
- [@open]
- [CREATE()]
- [PCREATE()]
- [CLONE()]
- [LASTCREATE()]
:::

