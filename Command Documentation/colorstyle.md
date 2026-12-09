# colorstyle
`SOCKSET colorstyle=<value>`<br>
`@SOCKSET [me|<descriptor>]=colorstyle,<value>`

You can override the color format you receive from SharpMUSH. Normally, SharpMUSH tries to guess what your client is capable of through telnet negotiation and your player flags. @sockset lets you inform SharpMUSH that your client can support more colors than expected.

Colorstyle options are:

- plain: Plain text. No markup whatsoever.
- hilite: You only receive hilite text. No colors, just ansi-hilite.
- 16color: You receive hilite text and the ANSI 16 colors.
- xterm256: You receive xterm-style 256 colors for text and background.
- truecolor: You receive 24-bit RGB colors for text and background. Also accepted as 'rgb' or '24bit'.
- auto: go back to what SharpMUSH determined was your client's capabilities.

SharpMUSH determines 'auto' from the terminal type your client reports (RFC 1091), including the MTTS capability bits when your client sends them. terminfo() shows the style in effect.

In the event that your client receives a color that it is unable to display, SharpMUSH will attempt to find a close match that can fit your client's capabilities.


::: seealso
- [ANSI]
- [COLOR]
- [XTERM256]
- [@SOCKSET]
- [ansi()]
- [colors()]
:::

