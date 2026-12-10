# @forwardlist
# FORWARDLIST
`@forwardlist <object>[=<list of objects>]`

If `<object>` is set AUDIBLE, any sound it hears which passes its @filter and @lock/filter is forwarded (prefixed with its @prefix) to each of the objects given in its @forwardlist attribute, in much the same way as puppets forward sound to their owners. A room in the list passes the sound to everything in it.

The list is separated by spaces. Each entry can be a dbref, `me`, `here`, or a name you could use to find the object, such as `*Bob` for a player. A name is stored as that object's objid, so the list still names the same object after it moves or is renamed.

In order to forward to an object, you must either control it, have the pemit_all power, or pass its @lock/forward. (If you want to allow all objects you own to forward to you, regardless of whether or not they control you, use `@lock/forward me=$me`)


::: seealso
- [@filter]
- [@prefix]
- [AUDIBLE]
- [PUPPET]
- [@debugforwardlist]
- [LOCKING]
:::

