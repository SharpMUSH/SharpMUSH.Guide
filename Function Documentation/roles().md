# roles()
<!-- since: 0.9.0 -->
`roles(<object>[, <category>])`

  Returns the short names of the roles `<object>` holds, its own and its account's, highest priority first, with `everyone` last. With `<category>`, only the roles in that category.

  You may ask only about an object whose roles you may see: yourself, and what you control. Staff may ask about anyone, and an object may ask about whoever its owner may. Otherwise the answer is `#-1 PERMISSION DENIED`. See [roles seeing].

  A player holding `game.hide.roles` hides its roles from staff ranked below it, and they get only `everyone`; hasrole() still answers them. See [roles hidden].

  Example:
```sharp
think roles(*Ariel)
moderator player everyone
think roles(*Ariel,Staff)
moderator
```


::: seealso
- [HASROLE()]
- [PERMISSION()]
- [@role]
- [BITTYPE()]
- [roles]
:::

