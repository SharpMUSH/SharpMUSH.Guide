# playermem()
<!-- since: 0.9.0 -->
`playermem(<player>)`

  Returns how many bytes everything `<player>` owns holds, the player included, counted as [objmem()] counts one object. You must be able to examine `<player>`; otherwise it returns `#-1 PERMISSION DENIED: CANNOT EXAMINE`. A name that is not a player's returns `#-1 NO MATCH`.

```sharp
> think [objmem(me)] [objmem(Box)] [playermem(me)]
99 20 119
```

::: seealso
- [OBJMEM()]
- [PLAYMEM()]
- [SIZE()]
:::

