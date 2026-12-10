# eval()
# get_eval()
<!-- since: 0.9.0 -->
`eval(<object>, <attribute>)`<br>
`eval(<string>)`<br>
`get_eval(<object>/<attribute>)`

  eval() with one argument, as TinyMUX takes it, evaluates `<string>` once more, as s() does: `think eval(lit([add(1,2)]))` gives `3`.

  eval() and get_eval() are similar to ufun(), in that they evaluate the given `<attribute>` on `<object>`. However, they change the enactor (%#) to the object executing the eval (%!). It does not modify the stack (%0-%9), so the attribute being evaled sees the same values for them that the calling code does. Unless you need this behavior, it is better to use u() instead, which hides the caller's stack.

  Example:
```sharp
&TEST Foo=%b%b%b-[name(me)] (%n)
&CMD Foo=$test: @emit ufun(me/test) ; @emit eval(me, test)
test
-Foo (Mike)
-Foo (Foo)
```


::: seealso
- [GET()]
- [u()]
- [EDEFAULT()]
:::

