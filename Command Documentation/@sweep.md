# @sweep
<!-- since: 0.9.0 -->
`@sweep[/connected][/here][/inventory][/exits][/commands][/listeners][/players]`

@sweep gives you a list of the objects that are listening in your location, including the room you are in. Most objects only listen for a particular string or phrase, so they normally do not pose a problem if you need privacy. You will have to be careful of players and puppets since they will hear everything you say and do. (And might post the same to r.g.m!)

The options are switches; an argument is ignored. With `/connected`, only connected players and puppets owned by connected players are shown. `/here` checks only your location, `/inventory` only the objects you carry, and `/exits` only AUDIBLE exits in your room.

`/commands` lists only objects with $-commands, `/listeners` only those that hear (players, puppets, ^-listens and AUDIBLE objects), and `/players` every player and puppet, connected or not. They may be combined; `/connected` and `/exits` list what they list whichever are given.


::: seealso
- [@scan]
- [SCAN()]
:::

