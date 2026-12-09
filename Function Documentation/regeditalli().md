# regedit()
# regeditall()
# regediti()
# regeditalli()
<!-- since: 0.9.0 -->
`regedit(<string>, <regexp>, <replace>[, ... , <regexpN>, <replaceN>])`<br>
`regediti(<string>, <regexp>, <replace>[, ... , <regexpN>, <replaceN>])`<br>
`regeditall(<string>, <regexp>, <replace>[, ... , <regexpN>, <replaceN>])`<br>
`regeditalli(<string>, <regexp>, <replace>[, ... , <regexpN>, <replaceN>])`

  These functions edit `<string>`, replacing the part of the string which matches the regular expression `<regexp>` with the accompanying `<replace>`. In `<replace>`, the string "$`<number>`" is expanded during evaluation to the `<number>`th sub-expression, with $0 being the entire matched section. If you use named sub-expressions `(?<name>subexpr)`, they are referred to with "$`<name>`". Note that, with named sub-expressions, the "<>" are literal.

  regedit() only replaces the first match, while regeditall() replaces all matches. The versions ending in i are case insensitive. The `<replace>` argument is evaluated once for each match, allowing for more complex transformations than is possible with straight replacement.

  Escape grouping parentheses for the default MUSH argument parser with `%(`/`%)`, as shown below. See [regexp syntax] for other escaping rules.

  Examples:
```sharp
say regedit(this test is the best string, %(?<char>.%)est, $<char>rash)
You say, "this trash is the best string"
say regeditall(this test is the best string, %(.%)est, capstr($1)rash)
You say, "this Trash is the Brash string"
```


::: seealso
- [EDIT()]
- [@edit]
- [regmatch()]
- [GRAB()]
:::

