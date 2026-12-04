# @debugforwardlist
# DEBUGFORWARDLIST
`@debugforwardlist <object>[=<list of objects>]`

When `<object>` has an @debugforwardlist attribute set, any debug output it produces (either because it has the DEBUG flag set, or because an attribute with the DEBUG attribute flag is evaluated) is forwarded to all the objects listed in the debugforwardlist.

The list is separated by spaces. Each entry can be a dbref, `me`, `here`, or a name you could use to find the object, such as `*Bob` for a player. A name is stored as that object's objid. In order to forward to an object, you must either control it, have the pemit_all power, or pass its @lock/forward.

```sharp
> @lock/forward me=$me
> @debugforwardlist Welcome Bot=me
> think get(Welcome Bot/DEBUGFORWARDLIST)
```
Output: the objid of whoever set it, such as `#12:1764455103000`. The lock lets objects you own forward to you; a thing does not control its owner.


::: seealso
- [debug]
- [@forwardlist]
- [LOCKING]
:::

