# cond()
# condall()
# ncond()
# ncondall()
<!-- since: 0.9.0 -->
`cond(<cond>, <expr>[, ... , <condN>, <exprN>][, <default>])`<br>
`condall(<cond>, <expr>[, ... , <condN>, <exprN>][, <default>])`<br>
`ncond(<cond>, <expr>[, ... , <condN>, <exprN>][, <default>])`<br>
`ncondall(<cond>, <expr>[, ... , <condN>, <exprN>][, <default>])`

  cond() evaluates `<cond>`s until one returns a true value. Should none return true, `<default>` is returned.

  condall() returns all `<expr>`s for those `<cond>`s that evaluate to true, or `<default>` if none are true.

  ncond() and ncondall() are identical to cond(), except it returns `<expr>`s for which `<cond>`s evaluate to false.

  Examples:
```sharp
say cond(0,This is false,#-1,This is also false,#123,This is true)
You say, "This is true"
```

    > say ncond(0,This is false,#-1,This is also false,#123,This is true)<br>
    You say, "This is false"

    > say ncondall(0,This is false,#-1,This is also false,#123,This is true)<br>
    You say, "This is falseThis is also false"


::: seealso
- [FIRSTOF()]
- [ALLOF()]
:::

