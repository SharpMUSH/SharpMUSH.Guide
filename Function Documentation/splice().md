# splice()
<!-- since: 0.9.0 -->
`splice(<list1>, <list2>, <word>[, <delimiter>[, <osep>]])`

  This function splices `<list1>` and `<list2>` together. `<list1>` and `<list2>` are space-separated lists of words.

  If a word in `<list1>` is the same as `<word>`, it is replaced by the word in the corresponding position in `<list2>`. Both lists must have the same<br>
  number of words. The result is joined by `<osep>`, the delimiter unless given; `@@` is none.

  Example:
```sharp
say splice(foo bar baz,eek moof gleep,bar)
You say, "foo moof baz"
```


::: seealso
- [MERGE()]
- [replace()]
- [TR()]
:::

