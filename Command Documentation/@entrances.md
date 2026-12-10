# @entrances
<!-- since: 0.9.0 -->
`@entrances[/<switch>] [<object>][=<begin>[, <end>]]`

`@entrances` lists what links to `<object>` (default: your location), by dbref: exits that lead there, things and players whose home it is, and rooms whose drop-to it is. `<begin>` and `<end>` limit the dbrefs searched. It outputs the dbrefs, as `entrances()` returns them, and says `Nothing found.` when there are none.

Switches, in any combination, limit the types: /exits, /things, /players (homes there) and /rooms (drop-tos there).

If you control `<object>`, or have the Search or See_All powers, you see every entrance; otherwise only those you can examine.

### Example
```sharp unchecked
> @entrances Hall
```
Output:
```text
+=============< Entrances to Hall(#5R) >==============+
| Entrance    Kind     From                          |
| -------------------------------------------------- |
| Lamp(#3T)   home                                   |
| Door(#7E)   exit     Side(#6R)                     |
+====================================================+
| Rooms 0 * Exits 1 * Things 1 * Players 0           |
+====================================================+
```

::: seealso
- [@link]
- [@search]
- [ENTRANCES()]
- [@find]
:::

