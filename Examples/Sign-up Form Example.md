# A Sign-up Form
Asks a player five questions, checks the answers, stores them, and lists them for staff. See [Forms](../Guides/Forms.md) for the rules behind it.

## Code
Create the desk as a Wizard. It answers anyone in the room it is dropped in; `@tel Watch Desk=#2` moves it to the Master Room when it is ready.

```sharp
@create Watch Desk
@set Watch Desk=!no_command
drop Watch Desk
&DATA Watch Desk=Applications, one branch per number.
@set Watch Desk/DATA=no_command
&CMD`JOIN Watch Desk=$+watch/join:@pemit %#=u(FUN`SCREEN`JOIN)
&FUN`SCREEN`JOIN Watch Desk=formtrigger({{"title":"Join the Harbour Watch","button":"success"}},me/DO`JOIN,Sign up,u(FUN`FIELD`NAME),u(FUN`FIELD`SHIFT),u(FUN`FIELD`YEARS),u(FUN`FIELD`WHY),u(FUN`FIELD`RULES))
&FUN`FIELD`NAME Watch Desk=field(text,Name on the roll,{{"required":true,"max":30,"placeholder":"Marrow","check":"me/FUN`CHECK`NAME"}})
&FUN`FIELD`SHIFT Watch Desk=field(choice,Shift,Dawn|Dusk|Night,{{"required":true,"values":"dawn|dusk|night"}})
&FUN`FIELD`YEARS Watch Desk=field(number,Years at sea,{{"min":0,"max":60,"width":6}})
&FUN`FIELD`WHY Watch Desk=field(long,Why the Watch?,{{"max":400,"hint":"A sentence or two is plenty."}})
&FUN`FIELD`RULES Watch Desk=field(check,I have read the rules,{{"required":true}})
&FUN`CHECK`NAME Watch Desk=if(filterbool(FUN`IS`TAKEN,lattr(me/DATA`*),%b,%b,%0),That name is already on the roll.)
&FUN`IS`TAKEN Watch Desk=not(comp(get(me/%0`NAME),%1,I))
&DO`JOIN Watch Desk=@break u(FUN`CHECK`NAME,%0)=@pemit %#=notice(WATCH,u(FUN`CHECK`NAME,%0),error);think setq(id,inc(get(me/DATA`NEXT)));&DATA`NEXT me=%q<id>;@include me/INC`STORE`APPLICATION=%0,%1,%2,%3;@pemit %#=notice(WATCH,Application %q<id> is in: %0 for the %1 shift.,ok)
&INC`STORE`APPLICATION Watch Desk=&DATA`%q<id>`FROM me=%:;&DATA`%q<id>`NAME me=%0;&DATA`%q<id>`SHIFT me=%1;&DATA`%q<id>`YEARS me=%2;&DATA`%q<id>`WHY me=%3;&DATA`%q<id>`WHEN me=secs()
```

- `formtrigger()` runs ``DO`JOIN`` on the desk when the form is sent, with the answers as `%0` to `%4`.
- `"values"` is what each choice sends: the player picks `Dusk` and the code gets `dusk`.
- ``FUN`CHECK`NAME`` returns the reason a name is refused, or nothing to accept it.
- ``DO`JOIN`` is queued after that check, so its `@break` checks again just before storing. Two forms sent at the same moment cannot sign the same name up twice.
- ``INC`STORE`APPLICATION`` stores the answers as they are. They are never passed to `u()` or `s()`, so a name of `[name(me)]` stays those characters.

The list for staff, behind a permission of its own:

```sharp
@permission/define watch.manage=Staff/Read applications to the Harbour Watch
&CMD`LIST Watch Desk=$+watch/list:@assert permission(%#,watch.manage)=@pemit %#=notice(WATCH,Only the Watch's officers can read the applications.,error);@pemit %#=u(FUN`SCREEN`LIST,u(FUN`LIST`APPLICATIONS))
&FUN`LIST`APPLICATIONS Watch Desk=iter(sort(filterbool(FUN`IS`APPLICATION,lattr(me/DATA`*))),after(%i0,`))
&FUN`IS`APPLICATION Watch Desk=isint(after(%0,`))
&FUN`SCREEN`LIST Watch Desk=box(if(%0,u(FUN`DISPLAY`TABLE,%0),No applications are waiting.),Harbour Watch applications)
&FUN`DISPLAY`TABLE Watch Desk=ldatatable({{"delim":"%*<|>","nowrap":"1%*<|>3%*<|>4","grow":"%*<|>1","filter":true,"sort":"1"}},>#%*<|>Name%*<|>Shift%*<|>Sent,iter(%0,u(FUN`DISPLAY`ROW,%i0),%b,%*<^>),%*<^>)
&FUN`DISPLAY`ROW Watch Desk=%0%*<|>[unmark(get(me/DATA`%0`NAME))]%*<|>[get(me/DATA`%0`SHIFT)]%*<|>[when(get(me/DATA`%0`WHEN),,relative)]
&CMD`READ Watch Desk=$+watch/read *:@assert permission(%#,watch.manage)=@pemit %#=notice(WATCH,Only the Watch's officers can read the applications.,error);@assert cand(isint(%0),hasattr(me,DATA`%0`NAME))=@pemit %#=notice(WATCH,There is no application %0.,warn);@pemit %#=u(FUN`SCREEN`READ,%0)
&FUN`SCREEN`READ Watch Desk=box(fields(,Name,get(me/DATA`%0`NAME),Shift,get(me/DATA`%0`SHIFT),Years at sea,get(me/DATA`%0`YEARS),Sent,when(get(me/DATA`%0`WHEN)))%r[rule(Why the Watch?)]%r[get(me/DATA`%0`WHY)],Application %0)
```

`@role/allow <role>=watch.manage` gives the permission to a role you have, and `@role/assign *<player>=<role>` gives a player the role.

The cells are split on the marked delimiter `%*<|>`, and `unmark()` goes round what the player typed, so a `|` in a name stays in its cell. `"sort"` and `"filter"` add sort buttons and a search box in the web portal.

## Invoking the command:
`+watch/join`

## Expected Output
The web portal shows boxes and a button. A client that draws no forms gets:

```text
+=========================< Join the Harbour Watch >=========================+
| * Name on the roll (required)                                              |
| * Shift: Dawn, Dusk or Night, required                                     |
| * Years at sea (a number)                                                  |
| * Why the Watch? (several lines)                                           |
| * I have read the rules (must be yes)                                      |
| Type @fill ecd167fe to fill it in.                                         |
+============================================================================+
```

`@fill` then asks one question at a time. `four` is refused at once, because the field takes a number:

```text
> @fill ecd167fe
Filling in a form. Type .back to go back a question, or @input/cancel to leave.
Name on the roll (1 of 5, required), at most 30 characters.
> Wren
Shift (2 of 5, required). Choose 1 Dawn, 2 Dusk, 3 Night.
> 2
Years at sea (3 of 5), a whole number from 0 to 60.
> four
Years at sea must be a whole number from 0 to 60.
Years at sea (3 of 5), a whole number from 0 to 60.
> 4
Why the Watch? (4 of 5). Type %r for a new line. A sentence or two is plenty.
> The lamps on the pier need better care.
I have read the rules (5 of 5, required). Yes or no?
> yes
Name on the roll: Wren
Shift: Dusk
Years at sea: 4
Why the Watch?: The lamps on the pier need better care.
I have read the rules: yes
Sign up? Type yes to send it.
> yes
[WATCH] Done: Application 1 is in: Wren for the dusk shift.
```

A name already on the roll is refused when the form is sent, and nothing is stored:

```text
That name is already on the roll.
```

`+watch/list` and `+watch/read 1`, as a Wizard:

```text
> +watch/list
+=======================< Harbour Watch applications >=======================+
| #  Name                                                        Shift  Sent |
| -------------------------------------------------------------------------- |
| 1  Wren                                                        dusk   now  |
+============================================================================+
> +watch/read 1
+==============================< Application 1 >=============================+
| Name:         Wren                                                         |
| Shift:        dusk                                                         |
| Years at sea: 4                                                            |
| Sent:         Tue 22 Dec 2026 19:49 UTC                                    |
+=============================< Why the Watch? >=============================+
| The lamps on the pier need better care.                                    |
+============================================================================+
```

`+watch/list`, as a player without the permission:

```text
[WATCH] Error: Only the Watch's officers can read the applications.
```
