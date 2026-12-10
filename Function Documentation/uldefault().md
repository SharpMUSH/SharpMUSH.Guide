# udefault()
# uldefault()
<!-- since: 0.9.0 -->
`udefault([<object>/]<attribute>, <default case>[, <arg0>[, ... , <arg29>]])`<br>
`uldefault([<object>/]<attribute>, <default case>[, <arg0>[, ... <arg29>]])`

  If the given `<attribute>` on `<object>` (or the caller, if no `<object>` is given) exists, the attribute is evaluated, and the result returned. Up to thirty `<arg>`s can be passed to the attribute, as per ufun().

  If the attribute does not exist, `<default case>` is evaluated and returned instead. The `<default case>` is not evaluated if the attribute exists. An attribute you may not read or evaluate is refused with `#-1 NO PERMISSION TO GET ATTRIBUTE` or `#-1 PERMISSION DENIED`, as ufun() refuses it.

  uldefault() saves the global q-registers (%q0-%q9, %qa-%qz, etc) before evaluation, and restores them afterwards, as per ulocal().

  Examples:
```sharp
&TEST me=center(%0,5,*)
say udefault(Test,-- BOOM --,ACK)
You say, "*ACK*"
&TEST me
say udefault(me/Test,-- BOOM --,ACK)
You say, "-- BOOM --"
```


::: seealso
- [GET()]
- [EVAL()]
- [u()]
- [DEFAULT()]
- [EDEFAULT()]
- [ulocal()]
- [LOCALIZE()]
- [u2default()]
:::

