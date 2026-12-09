# @elock
# @eunlock
<!-- since: 0.9.0 -->
`@elock <object>[=<key>]`<br>
`@eunlock <object>`

@elock sets the Enter @lock for `<object>` to `<key>`, or clears the the lock if no `<key>`. is given. @eunlock removes the Enter @lock for `<object>`.

@elock and @eunlock are deprecated and uses of them should be replaced by<br>
`@lock/enter <object>[=<key>]`<br>
and<br>
`@lock/enter <object>`


::: seealso
- [LOCKING]
- [locktypes]
- [enter]
- [ENTER_OK]
:::

