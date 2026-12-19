# "
# say
<!-- since: 0.9.0 -->
`say[/noeval] <message>`<br>
`"<message>`

Says `<message>` out loud. The message will be enclosed in double-quotes. A single double-quote is the abbreviation for this common command. If the `/noeval` switch is given, `<message>` will not be evaluated.

If you have a SPEECHMOD attribute set, it will be evaluated with `<message>` passed as %0 or `%<message>` and " (a double-quote) passed as %1 or `%<type>`. The result is shown instead of `<message>`, as long as it evaluates to a non-empty string.

If `<message>` begins with a double-quote and the chat_strip_quote @config option is on, the leading " will be stripped.

Phone keyboards often turn " into a curly double quote. While the smart_quote_say @config option is on (the default), a line that starts with either curly double quote (the opening or the closing one) says the rest too.


::: seealso
- [:]
- [whisper]
- [@SPEECHMOD]
- [@emit]
- [page]
- [gs talking]
- [POSE()]
:::

