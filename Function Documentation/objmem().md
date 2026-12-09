# objmem()
<!-- since: 0.9.0 -->
`objmem(<object>)`

  Returns how many bytes `<object>` holds: its name, each attribute's name and value (colour counts as the ANSI codes that draw it), and each lock's name and key, counted as UTF-8. The box below holds its name (3 bytes), then NOTE (4) and its value (13). You must be able to examine `<object>`; otherwise it returns `#-1 PERMISSION DENIED: CANNOT EXAMINE`.

```sharp
> @create Box
> think objmem(Box)
3
> &NOTE Box=Hello, world.
> think objmem(Box)
20
```

::: seealso
- [PLAYERMEM()]
- [SIZE()]
- [PLAYMEM()]
:::

