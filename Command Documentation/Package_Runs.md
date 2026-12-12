#  Package              Runs
1  pins                 marks/TRANSFORM`CARD
2  stamps (needs pins)  marks/TRANSFORM`CARD`STAMP
```

## Slot order

`@package/slot/order <package-id>/<slot>=<package-id> [<package-id> ...]`

The order is yours. A contribution always runs after the contributions of the packages it needs; within that, a new contribution goes last, and `@package/slot/order` puts the packages you name first, in that order, and the rest after them as they were. A package named before one it needs runs after it, and the command says so. Only a slot that takes attributes has an order to set.

### Examples

```sharp
> @package/slot/order board/card=stamps
```

Output:

```
PACKAGE: board/card runs pins, then stamps.
PACKAGE: stamps runs after pins, which it needs.
```

## Exporting objects as a package

`@package/scan <objects>`<br>
`@package <objects>=<package-id>[,<version>[,<description>[,<title>]]]`

`<objects>` is a space-separated list of dbrefs or names. The manifest is the same format the web authoring panel produces at `/admin/packages/author`.

`@package/scan` is read-only: it lists each object, the manifest ref it would be given, and any dbrefs the objects reference *outside* the selection.

`@package <objects>=<package-id>` exports the selection and pemits the resulting manifest back to you. Dbrefs that point at another selected object are converted to symbolic `{{ref}}` tokens automatically. `<version>` defaults to `1.0.0`, `<description>` defaults to an auto-generated note, and `<title>`, the name the package is listed under, defaults to the first object's name.

This single-step export only succeeds when the selection is **self-contained**: every dbref in the objects' attributes points at another selected object. If any attribute references an object outside the selection, that dbref must be classified as a well-known object or a configure parameter, which is done in the web authoring panel; `@package` will tell you which dbrefs are unresolved and point you there.

`@package` obeys the same visibility rules as `@decompile`: an object must pass your examine permission, and only the attributes you can see (VEILED attributes excluded) are scanned or written into the manifest.

::: seealso
- [chain()]
- [@decompile]
- [@plugin]
- [Messages]
:::

