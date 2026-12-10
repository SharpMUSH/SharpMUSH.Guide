# fmod()
<!-- since: 0.9.0 -->
`fmod(<number>, <divisor>)`

  Similar to remainder() but may take floating point arguments. The return value is `<number>` - n * `<divisor>`, where n is the quotient of `<number>` / `<divisor>`, rounded towards zero. The result has the same sign as `<number>` and a magnitude less than the magnitude of `<divisor>`.

  Example:
```sharp
think fmod(6.1,2.5)
1.1
```

::: seealso
- [DIV()]
- [MOD()]
- [LMATH()]
:::

