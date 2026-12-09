# @find
<!-- since: 0.9.0 -->
`@find [<name>][=<begin>, <end>]`

Displays the name and dbref of every room, thing, or player you control whose name matches `<name>`. If `<begin>` and `<end>` are given, @find will start at the `<begin>`th object in the database, and will not search past the `<end>`th object.

`@find` outputs the dbrefs found, separated by spaces.

You may wish to use the @search command instead, which can filter the results more complexly.


::: seealso
- [@search]
- [lsearch()]
- [@entrances]
:::

