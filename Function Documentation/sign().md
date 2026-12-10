# sign()
<!-- since: 0.9.0 -->
`sign(<number>)`

  Essentially returns the sign of a number -- 0 if the number is 0, 1 if the number is positive, and -1 if the number is negative. This is equivalent to bound(`<number>`, -1, 1).

  Example:
```sharp
say sign(-4)
You say, "-1"
```

    > say sign(2)<br>
    You say, "1"

    > say sign(0)<br>
    You say, "0"


::: seealso
- [ABS()]
- [BOUND()]
:::

