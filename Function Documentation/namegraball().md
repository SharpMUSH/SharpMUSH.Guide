# namegrab()
# namegraball()
<!-- since: 0.9.0 -->
`namegrab(<dbref list>, <name>[, <delimiter>])`<br>
`namegraball(<dbref list>, <name>[, <delimiter>])`

  The namegrab() function returns the first dbref in the list that would match `<name>` as if you were checking num() or locate(). An exact match has priority over partial matches.

  namegraball() returns all dbrefs whose names would be matched by `<name>`.

  Examples: #0 = Room Zero, #1 = One, #2 = Master Room<br>
    > say namegrab(#0 #1 #2,room)<br>
    You say, "#0"<br>
    > say namegrab(#0 #1 #2,master room)<br>
    You say, "#2"<br>
    > say namegraball(#0 #1 #2,room)<br>
    You say, "#0 #2"


::: seealso
- [NAMELIST()]
- [locate()]
:::

