# pemit()
# nspemit()
# prompt()
# nsprompt()
<!-- since: 0.9.0 -->
`pemit(<object list|port numbers>, <message>)`<br>
`nspemit(<object list|port numbers>, <message>)`<br>
`prompt(<object list>, <message>)`<br>
`nsprompt(<object list>, <message>)`

  With an `<object list>`, pemit() will send each object on the list a message, as per the @pemit/list command. It returns nothing. It respects page-locks and HAVEN flags on players. With `<port numbers>`, pemit() sends the message to the specified ports only, like @pemit/port/list.

  nspemit() works like @nspemit/list.

  prompt() adds a telnet GOAHEAD to the end of the message, as per the @prompt command. nsprompt() that works like @nsprompt.


::: seealso
- [@prompt]
- [@nspemit]
- [PROMPT_NEWLINES]
:::

