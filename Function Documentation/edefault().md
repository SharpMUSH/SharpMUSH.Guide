# edefault()
<!-- since: 0.9.0 -->
`edefault([<obj>/]<attr>, <default case>)`

  This function returns the evaluated value of `<obj>`/`<attr>`, as if retrieved via the get_eval() function, if the attribute exists. Otherwise, it evaluates `<default case>`, and returns that; `<default case>` is only evaluated then. An attribute you may not read is refused with `#-1 NO PERMISSION TO GET ATTRIBUTE`, not answered with `<default case>`.

  Example:
```sharp
&TEST me=You have lost [rand(10)] marbles.
say edefault(me/Test,You have no marbles.)
You say, "You have lost 6 marbles."
```

    > &TEST me<br>
    > say edefault(me/Test,You have no marbles.)<br>
    You say, "You have no marbles."


::: seealso
- [GET()]
- [EVAL()]
- [u()]
- [DEFAULT()]
- [UDEFAULT()]
- [HASATTR()]
- [GET_EVAL()]
- [ULDEFAULT()]
:::

