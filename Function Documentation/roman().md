# roman()
<!-- since: 0.9.0 -->
`roman(<number>)`

  Writes `<number>`, a whole number from 1 to 3999999, in Roman numerals. Thousands from 4000 up, which take a bar over the letter on paper, are written in lower case: v is 5000, x 10000, l 50000, c 100000, d 500000 and m 1000000.

  Examples:
```sharp
think roman(1999)
MCMXCIX
think roman(4)
IV
think roman(777777)
dcclxxvMMDCCLXXVII
```

