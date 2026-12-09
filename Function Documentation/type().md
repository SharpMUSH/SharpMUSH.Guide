# type()
<!-- since: 0.9.0 -->
`type(<object>)`

  This function returns the type of an object - one of PLAYER, THING, EXIT or ROOM - or #-1 if the object can't be found.

  Examples:
```sharp
@create Test
think type(Test)
THING
think type(me)
PLAYER
think type(here)
ROOM
```


::: seealso
- [HASTYPE()]
- [TYPES OF OBJECTS]
- [KEEPTYPE()]
:::

