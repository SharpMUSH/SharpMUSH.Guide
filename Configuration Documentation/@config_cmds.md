# @config cmds
These options affect command behavior.

- `noisy_whisper=<boolean>`: Does whisper default to whisper/noisy?
- `smart_quote_say=<boolean>`: Does a line that starts with a curly double quote (the opening or closing one a phone keyboard types for ") say the rest, as " does? On by default; set it to no so only " is the say shortcut. See [say]
- `possessive_get=<boolean>`: Does "get container's object" work?
- `possessive_get_d=<boolean>`: Does it work on disconnected players?
- `link_to_object=<boolean>`: Can exits have objects as their destination?
- `owner_queues=<boolean>`: Are command queues kept per-owner, or per-object?
- `full_invis=<boolean>`: Should say by a dark player show up as 'Someone says,'?
- `wiz_noaenter=<boolean>`: If yes, dark players don't trigger @aenters.
- `really_safe=<boolean>`: Does SAFE prevent @nuking?
- `destroy_possessions=<boolean>`: When a player is destroyed, are their objects as well?
- `probate_judge=<dbref>`: The player who is given a destroyed player's objects, channels and feed kinds when they are kept. #1 by default.


