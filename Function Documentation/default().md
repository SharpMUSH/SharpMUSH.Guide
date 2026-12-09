# default()
<!-- since: 0.9.0 -->
`default([<obj>/]<attr>[, ... ,[<objN>]/<attrN>], <default>)`

  This function returns the value of the first `<obj>`/`<attr>` that exists, as if retrieved via the get() function. If none of them exists, it evaluates `<default>` and returns that; `<default>` is only evaluated then. An attribute you may not read is refused with `#-1 NO PERMISSION TO GET ATTRIBUTE`, not answered with `<default>`. Note further than an empty attribute counts as an existing attribute.

  This is useful for code that needs to return the value of an attribute, or an error message or default case, if that attribute does not exist.

  `<obj>` can be an account's `#acct:<key>`, which [account()] returns, as for [get()].

  Examples:
```sharp
&TEST me=apple orange banana
say default(me/Test, No fruits!)
You say, "apple orange banana"
```
```sharp
    > &TEST ME
    > say default(me/Test, No fruits!)
    You say, "No fruits!"
```

::: seealso
- [GET()]
- [HASATTR()]
- [u()]
- [EDEFAULT()]
- [UDEFAULT()]
- [STRFIRSTOF()]
- [ULDEFAULT()]
:::

