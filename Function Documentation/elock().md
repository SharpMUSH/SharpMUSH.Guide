# elock()
<!-- since: 0.9.0 -->
`elock(<object>[/<locktype>], <victim>)`

  elock() returns 1 if the `<victim>` would pass the @lock/`<locktype>` on `<object>`, and 0 if it would fail. Any locktype can be given, including user-defined "user:" @locks. If no `<locktype>` is given, it defaults to the Basic lock.

  You must be able to examine the lock, which means either that you must control `<object>`, it must be @set VISUAL, or the `<locktype>` lock must be @lset VISUAL.

  If the lock has a `role^` or `perm^` key, you must also be allowed to see the roles of `<victim>` (see [roles seeing]). If you may not, elock() returns `#-1 PERMISSION DENIED`.

  Examples:
```sharp
@lock/drop Dancing Slippers=#0
think elock(Dancing Slippers/drop, Princess)
0
```

    > @lock/user:test map==*Fred|=*George<br>
    > think elock(map/test,*Snape)<br>
    0


::: seealso
- [LOCKING]
- [locktypes]
- [TESTLOCK()]
- [LOCKFILTER()]
- [@lset]
- [@lock/user:<name>]
- [LOCK()]
:::

