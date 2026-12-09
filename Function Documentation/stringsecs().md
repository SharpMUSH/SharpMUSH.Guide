# stringsecs()
<!-- since: 0.9.0 -->
`stringsecs(<timestring>[, <precision>])`

  The stringsecs() function takes a string of the form produced by timestring() or etime() and converts it back into seconds.

  Examples:
```sharp
say stringsecs(5m 1s)
You say, "301"
```

    > say stringsecs(3y 2m 7d 5h 23m)<br>
    You say, "95232300"


::: seealso
- [TIMESTRING()]
- [etimefmt()]
- [CONVTIME()]
- [ETIME()]
:::

