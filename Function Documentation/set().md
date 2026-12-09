# set()
<!-- since: 0.9.0 -->
`set(<object>[/<attribute pattern>], <flag>)`<br>
`set(<object>, <attribute>:<value>)`

  This function is equivalent to @set, and can be used to toggle flags and set attributes. The two arguments to the function are the same as the arguments that would appear on either side of the '=' in @set, so ``set(me/CMD`*,no_inherit)`` changes every matching attribute. This function returns nothing.

  The attribute-setting ability of set() is deprecated. You should use attrib_set() instead; it's easier to read, and allows you to clear attributes, too.


::: seealso
- [ATTRIB_SET()]
- [@set]
- [WIPE()]
:::

