# graball()
# regraball()
# regraballi()
<!-- since: 0.9.0 -->
`graball(<list>, <pattern>[, <delim>[, <osep>]])`<br>
`regraball(<list>, <regexp>[, <delim>[, <osep>]])`<br>
`regraballi(<list>, <regexp>[, <delim>[, <osep>]])`

  These functions work identically to the grab() and regrab()/regrabi() functions, except they return all matches, not just the first: They return all words in the `<list>` which match `<pattern>`. If none match, an empty string is returned. `<delim>` defaults to a space, and `<osep>` defaults to `<delim>`.

  Examples:
```sharp
say graball(This is a test of a test,test)
You say, "test test"
say graball(This|is|testing|a|test,tes*,|)
You say, "testing|test"
say regraball(This is testing a test,s$)
You say, "This is"
```


::: seealso
- [element()]
- [GRAB()]
- [regmatch()]
:::

