# @package

`@package/list`<br>
`@package/info <package-id>`<br>
`@package/slots [<package-id>]`<br>
`@package/slot <package-id>/<slot>`<br>
`@package/scan <objects>`<br>
`@package <objects>=<package-id>[,<version>[,<description>[,<title>]]]`

@package shows the installed packages and who made them, and turns live objects into a softcode package manifest (`package.yaml`). It needs the `packages.admin` permission.

- [@package list]: the installed packages, with their authors and licenses
- [@package slots]: the slots packages declare, and the packages that fill them
- [@package export]: scanning objects and exporting them as a manifest

## Listing installed packages

`@package/list`<br>
`@package/info <package-id>`

`@package/list` lists every installed package with its version, its authors and its license, as its manifest names them. In a client that shows links, a package's id opens its `@package/info`. `@package/info <package-id>` shows one package: its version, its authors, license and homepage, where it was installed from, and when.

A package that names no author or license shows `-` in the list and `not named` in its info. The portal's Packages page shows the same credits beside each package.

### Examples

```sharp
> @package/info scene
```

## Slots

`@package/slots [<package-id>]`<br>
`@package/slot <package-id>/<slot>`

A slot is where one package runs other packages' code. A package declares one under `slots:` and fills one under `contributes:`. A softcode slot takes attributes; a plugin's slots and the server's `engine.*` slots take classes.

`@package/slots` lists every slot, its kind and its fillers in the order they run; with `<package-id>`, only that package's. `@package/slot` shows one slot, each filler with the fillers it needs in brackets. See `help @package slot order`.

An attribute slot's list is kept in the attribute it names, as `<objid>/<attribute>` words. Every install, update, rollback and uninstall rewrites it, keeping its order. The package runs it with `chain()`, `map()` or `iter()`.

### Examples

```sharp
> @package/slot board/card
```

Output:

```
=| board/card |=========================================
Kind:    pipeline
Kept in: #12:1765200000/SLOT`CARD

