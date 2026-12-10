# grab()
# regrab()
# regrabi()
<!-- since: 0.9.0 -->
`grab(<list>, <pattern>[, <delimiter>])`<br>
`regrab(<list>, <regexp>[, <delimiter>[, <osep>]])`<br>
`regrabi(<list>, <regexp>[, <delimiter>])`

  These functions return the first word in `<list>` which matches the pattern. For grab(), `<pattern>` is a wildcard pattern ([WILDCARDS]). For regrab() and regrabi(), the pattern is a regular expression. regrabi() is case-insensitive. `<delimiter>` defaults to a space.

  Basically, this is a much more efficient way to do:<br>
`elements(<list>, match(<list>, <pattern>[, <delimiter>])[, <delimiter>])`<br>
  or the regular expression variation thereof.


::: seealso
- [GRABALL()]
- [element()]
- [EXTRACT()]
- [ELEMENTS()]
- [regmatch()]
:::

