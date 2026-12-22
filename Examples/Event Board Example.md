# An Event Board
Lists events in each reader's own time zone, shows one event with a countdown and a map, and charts who is going. See [Rich Screens](../Guides/Rich%20Screens.md) for the functions it uses.

## Code
Create the desk as a Wizard. It answers anyone in the room it is dropped in; `@tel Event Desk=#2` moves it to the Master Room when it is ready. Every time it stores is in UTC.

```sharp
@create Event Desk
@set Event Desk=!no_command
drop Event Desk
&DATA Event Desk=Events, one branch per number.
@set Event Desk/DATA=no_command
&DATA`1`TITLE Event Desk=Lantern Festival
&DATA`1`START Event Desk=2026-12-25 02:00
&DATA`1`PLACE Event Desk=The Pier
&DATA`1`ABOUT Event Desk=Lanterns are lit along the pier at dusk. Bring one of your own.
&DATA`1`GOING Event Desk=9
&DATA`2`TITLE Event Desk=Dock Market
&DATA`2`START Event Desk=2026-12-26 20:00
&DATA`2`PLACE Event Desk=Fish Quay
&DATA`2`GOING Event Desk=4
&DATA`3`TITLE Event Desk=Night Watch Briefing
&DATA`3`START Event Desk=2026-12-28 22:00
&DATA`3`PLACE Event Desk=Watch House
&DATA`3`GOING Event Desk=6
&FUN`LIST`EVENTS Event Desk=iter(sort(lattr(me/DATA`*)),after(%i0,`))
```

The list:

```sharp
&CMD`EVENTS Event Desk=$+events:@pemit %#=u(FUN`SCREEN`LIST)
&FUN`SCREEN`LIST Event Desk=box(ldatatable({{"delim":"%*<|>","nowrap":"1%*<|>3","grow":"%*<|>1","sort":"3"}},>#%*<|>Event%*<|>Starts%*<|>Where,iter(u(FUN`LIST`EVENTS),u(FUN`DISPLAY`ROW,%i0),%b,%*<^>),%*<^>),Events)
&FUN`DISPLAY`ROW Event Desk=%0%*<|>[unmark(get(me/DATA`%0`TITLE))]%*<|>[when(get(me/DATA`%0`START),UTC,,short)]%*<|>[unmark(get(me/DATA`%0`PLACE))]
```

`when()` marks a moment instead of writing it out, so the same line is right for every reader. The zone given to it is the one the time is written in.

One event, with a small world map:

```sharp
@create Coast
@world/create Coast
@world/paint Coast/0,0:8,2=water
@world/paint Coast/0,3:8,4=town
@world/paint Coast/4,1:4,2=pier
&MAP`LEGEND`WATER`CHAR Coast=~
&MAP`LEGEND`TOWN`CHAR Coast=#
&MAP`LEGEND`PIER`CHAR Coast==
&DATA`1`AT Event Desk=4,2
&DATA`1`ROUTE Event Desk=The pier runs south from the middle of the town into the harbour.
think attrib_set(Event Desk/MAP,num(Coast))
&CMD`EVENT Event Desk=$+event *:@assert cand(isint(%0),hasattr(me,DATA`%0`TITLE))=@pemit %#=notice(EVENTS,There is no event %0.,warn);@pemit %#=u(FUN`SCREEN`EVENT,%0)
&FUN`SCREEN`EVENT Event Desk=card(u(FUN`DISPLAY`BODY,%0)[if(hasattr(me,DATA`%0`AT),%r%r[u(FUN`DISPLAY`MAP,%0)])],get(me/DATA`%0`TITLE),Tell a friend: [copy(+event %0)])
&FUN`DISPLAY`BODY Event Desk=when(get(me/DATA`%0`START),UTC)%r[when(get(me/DATA`%0`START),UTC,countdown,,Starts in,Started)]%r%r[get(me/DATA`%0`ABOUT)]
&FUN`DISPLAY`MAP Event Desk=figure(,get(me/DATA`%0`ROUTE),worlddraw(get(me/MAP),before(get(me/DATA`%0`AT),%,),after(get(me/DATA`%0`AT),%,),0,2,@),left,fields(,Where,get(me/DATA`%0`PLACE),@,You arrive here))
```

`copy()` puts a copy button after the text in the web portal. `figure()` with no address shows the drawn map to those who can see it, and reads the route to a screen reader.

The chart:

```sharp
&CMD`TURNOUT Event Desk=$+events/turnout:@pemit %#=u(FUN`SCREEN`TURNOUT,u(FUN`LIST`EVENTS))
&FUN`SCREEN`TURNOUT Event Desk=box(chart(bar,iter(%0,default(me/DATA`%i0`GOING,0),%b,%*<|>),iter(%0,unmark(get(me/DATA`%i0`TITLE)),%b,%*<|>),%*<|>),Who is going)
```

The titles have spaces in them and may have a `|`, so both lists are split on the marked delimiter `%*<|>`, and `unmark()` goes round each title.

## Invoking the commands:
`+events`, `+event 1` and `+events/turnout`

## Expected Output
`+events`, for a player who has set no `TZ`:

```text
+=================================< Events >=================================+
| #  Event                                     Starts            Where       |
| -------------------------------------------------------------------------- |
| 1  Lantern Festival                          2026-12-25 02:00  The Pier    |
| 2  Dock Market                               2026-12-26 20:00  Fish Quay   |
| 3  Night Watch Briefing                      2026-12-28 22:00  Watch House |
+============================================================================+
```

`+events`, for a player whose `TZ` is `America/Chicago`:

```text
+=================================< Events >=================================+
| #  Event                                     Starts            Where       |
| -------------------------------------------------------------------------- |
| 1  Lantern Festival                          2026-12-24 20:00  The Pier    |
| 2  Dock Market                               2026-12-26 14:00  Fish Quay   |
| 3  Night Watch Briefing                      2026-12-28 16:00  Watch House |
+============================================================================+
```

`+event 1`:

```text
+============================< Lantern Festival >============================+
| Fri 25 Dec 2026 02:00 UTC                                                  |
| Starts in 2 days 6 hours                                                   |
|                                                                            |
| Lanterns are lit along the pier at dusk. Bring one of your own.            |
|                                                                            |
| #####  Where: The Pier                                                     |
| #####  @:     You arrive here                                              |
| ~~@~~                                                                      |
| ~~=~~                                                                      |
| ~~~~~                                                                      |
+============================================================================+
| Tell a friend: +event 1                                                    |
+============================================================================+
```

`+event 1` in screen reader mode:

```text
Lantern Festival
Fri 25 Dec 2026 02:00 UTC
Starts in 2 days 6 hours

Lanterns are lit along the pier at dusk. Bring one of your own.

Image: The pier runs south from the middle of the town into the harbour.
Where: The Pier
@: You arrive here
Tell a friend: +event 1
```

`+events/turnout`:

```text
+==============================< Who is going >==============================+
| Lantern Festival     ################################################### 9 |
| Dock Market          ####################### 4                             |
| Night Watch Briefing ################################## 6                  |
+============================================================================+
```
