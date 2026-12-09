# index()
<!-- since: 0.9.0 -->
`index(<list>, <character>, <first>, <length>)`

  This function is similar to extract(), except that it requires four arguments, while extract() uses defaults for its arguments if they aren't given. The function returns `<length>` items starting from the `<first>` position. Trailing spaces are trimmed.

  Examples:
```sharp
say index(Cup of Tea | Mug of Beer | Glass of Wine, |, 2, 1)
You say, "Mug of Beer"
```

    > say index(%rtoy boat^%rblue tribble^%rcute doll^%rred ball,^,2,2)<br>
    You say, "<br>
    blue tribble^<br>
    cute doll"


::: seealso
- [EXTRACT()]
- [ELEMENTS()]
- [GRAB()]
:::

