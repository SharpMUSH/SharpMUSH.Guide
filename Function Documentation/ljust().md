# ljust()
<!-- since: 0.9.0 -->
`ljust(<string>, <length>[, <fill>[, <truncate?>]])`

  This function returns `<string>`, padded with the string `<fill>` until it's `<length>` characters long. `<fill>` can be more than one character in length, and defaults to a single space.

  If `<string>` is longer than `<length>`, it will be returned unaltered, unless `<truncate?>` is true, in which case only the first `<length>` characters of `<string>` are returned. With the `mux_justify` @config option on, it is cut unless `<truncate?>` is 0, as TinyMUX's ljust() always cuts. See [compatibility config].

  Examples:
```sharp
say ljust(foo,6)
You say, "foo   "
```

    > say %r0[ljust(foo,6,-)]7%r01234567<br>
    You say, "<br>
    0foo---7<br>
    01234567"

    > say ljust(foo,12,=+)<br>
    You say, "foo=+=+=+=+="

    > say ljust(This is too long,9,,1)<br>
    You say, "This is t"


::: seealso
- [align()]
- [CENTER()]
- [RJUST()]
- [LEFT()]
- [LPAD()]
:::

