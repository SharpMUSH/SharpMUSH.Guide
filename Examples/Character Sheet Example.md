# A Character Sheet command
Shows a character's name, abilities, combat values and gear as one screen with named regions. See [Rich Screens](../Guides/Rich%20Screens.md) for the functions it uses.

## Code
Create the desk as a Wizard. It reads other players' attributes, so it gets the `see_all` power. It answers anyone in the room it is dropped in; `@tel Sheet Desk=#2` moves it to the Master Room when it is ready.

```sharp
@create Sheet Desk
@set Sheet Desk=!no_command
@power Sheet Desk=see_all
drop Sheet Desk
&CMD`SHEET Sheet Desk=$+sheet:@pemit %#=u(FUN`SCREEN`SHEET,%:)
&FUN`SCREEN`SHEET Sheet Desk=areas({{"joined":true,"class":"sheet"}},head head|side main|gear gear,head,u(FUN`REGION`HEAD,%0),side,u(FUN`REGION`ABILITIES,%0),main,u(FUN`REGION`COMBAT,%0),gear,u(FUN`REGION`GEAR,%0))
&FUN`REGION`HEAD Sheet Desk=card(get(%0/SHEET`CALLING)%, level [get(%0/SHEET`LEVEL)],name(%0))
&FUN`REGION`ABILITIES Sheet Desk=card(fields(,Strength,get(%0/SHEET`STR),Dexterity,get(%0/SHEET`DEX),Wits,get(%0/SHEET`WITS)),Abilities)
&FUN`REGION`COMBAT Sheet Desk=card(gauge(get(%0/SHEET`HP),get(%0/SHEET`MAXHP),Health)%r[tip(Armour [get(%0/SHEET`ARMOUR)],10 + Dexterity + coat)]%r[tip(Initiative +[get(%0/SHEET`INIT)],Rolled when a fight starts)],Combat)
&FUN`REGION`GEAR Sheet Desk=card(bullets(get(%0/SHEET`GEAR),|),Gear)
```

``FUN`SCREEN`SHEET`` holds the plan and nothing else. In the template `|` ends a row and a space ends a cell, so `head` fills the top row and `side` and `main` share the middle one. Each region is an attribute of its own and can be moved or changed alone. `%:` is the objid of the player who typed the command, and `%,` is a comma that does not end an argument.

No width is given: each reader gets the sheet at the width their client reported.

The numbers are attributes on the character. A player can set these to anything, so in a real game the character generator sets them, with the `wizard` flag on `SHEET`.

```sharp
&SHEET`CALLING me=Harbour Watch sergeant
&SHEET`LEVEL me=3
&SHEET`STR me=2
&SHEET`DEX me=4
&SHEET`WITS me=3
&SHEET`HP me=18
&SHEET`MAXHP me=24
&SHEET`ARMOUR me=15
&SHEET`INIT me=4
&SHEET`GEAR me=Storm lantern|Oilskin coat|Whistle
```

## Invoking the command:
`+sheet`

## Expected Output
On a client 78 columns wide, without Unicode:

```text
+=< Marrow >=================================================================+
| Harbour Watch sergeant, level 3                                            |
+======================================+=====================================+
| Abilities                            | Combat                              |
| Strength:  2                         | Health [################------] 75% |
| Dexterity: 4                         | Armour 15 (10 + Dexterity + coat)   |
| Wits:      3                         | Initiative +4 (Rolled when a fight  |
|                                      | starts)                             |
+=< Gear >=============================+=====================================+
| * Storm lantern                                                            |
| * Oilskin coat                                                             |
| * Whistle                                                                  |
+============================================================================+
```

On a client 24 columns wide, where two regions no longer fit side by side:

```text
+=< Marrow >===========+
| Harbour Watch        |
| sergeant, level 3    |
+=< Abilities >========+
| Strength:            |
|   2                  |
| Dexterity:           |
|   4                  |
| Wits:                |
|   3                  |
+=< Combat >===========+
| Health [#####--] 75% |
| Armour 15 (10 +      |
| Dexterity + coat)    |
| Initiative +4        |
| (Rolled when a fight |
| starts)              |
+=< Gear >=============+
| * Storm lantern      |
| * Oilskin coat       |
| * Whistle            |
+======================+
```

In screen reader mode (`SOCKSET screenreader=on`):

```text
Marrow
Harbour Watch sergeant, level 3
Abilities
Strength: 2
Dexterity: 4
Wits: 3
Combat
Health: 18 of 24 (75%)
Armour 15 (10 + Dexterity + coat)
Initiative +4 (Rolled when a fight starts)
Gear
Storm lantern
Oilskin coat
Whistle
```

The web portal draws one panel with shared edges, and shows the explanation in each `tip()` when the reader points at the text.
