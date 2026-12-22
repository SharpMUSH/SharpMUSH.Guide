# Rich Screens: Regions, Times, Charts, Maps and Pictures

[Layout](Layout.md) covers boxes, tables and labelled values. This guide covers the functions for a screen with several parts, and for things that are not plain words: a time, an amount, a place, a picture. The web portal draws the real thing. Every other client gets it as characters or in words, from the same call.

An older game may not have these. `help areas()` on the game says whether it has `areas()`, and the same goes for the rest.

## Pick the function by what the reader needs

| The reader needs | Use | Not |
|---|---|---|
| Different parts, each in a fixed place | `areas()` | nested `flex()` calls |
| A row of equal parts that may wrap | `flex()` with `"wrap":true` | `areas()` |
| One record per line, compared by column | `ldatatable()` | `areas()` or `grid()` |
| A date or a time | `when()` | `timefmt()` with the enactor's zone |
| One number against its maximum | `gauge()` | `chart()` |
| One headline number | `stat()` | `chart()` |
| Several numbers to compare | `chart(bar, ...)` | a column of `repeat(#, ...)` |
| A trend over time | `chart(line, ...)`, or `spark` in a field or cell | |
| What leads to what | `graph()` | arrows typed by hand |
| Text to paste somewhere else | `copy()` | text inside a box |
| What a word means | `tip()` | a legend elsewhere on the screen |

## Regions: areas()

`areas(<options>, <template>, <name>, <block>, ...)` places named blocks by a plan. In the template `|` ends a row and a space ends a cell. A name used in neighbouring cells is one region covering them all.

```sharp
think areas({{"joined":true}},head head|side main,head,card(Harbour Watch sergeant,Marrow),side,card(Strength 2%rDexterity 4,Abilities),main,card(gauge(18,24,Health),Combat))
```

```text
+=< Marrow >=================================================================+
| Harbour Watch sergeant                                                     |
+======================================+=====================================+
| Abilities                            | Combat                              |
| Strength 2                           | Health [################------] 75% |
| Dexterity 4                          |                                     |
+======================================+=====================================+
```

- Every row has the same number of cells, and every region is a rectangle. Otherwise the answer is `#-1 INVALID AREA TEMPLATE`. A block for a name the template lacks answers `#-1 NO SUCH AREA`.
- Put what matters most at the top left. A screen reader hears the regions in template order, and a narrow client stacks them in it.
- `"joined":true` draws one frame with shared edges. Give each region a `card()`, whose own sides go inside the frame. A `box()` keeps its border in the portal.
- Leave the width out.
- Keep the template in one attribute and each region in its own, as in the [character sheet](../Examples/Character%20Sheet%20Example.md). A region can then be moved or changed alone.
- Name regions with letters, digits, `-` and `_`, starting with a letter. A portal stylesheet can then place them by name.

`"class"` and `"id"` are options of every layout function. They add `ms-c-<class>` and `ms-id-<id>` in the portal for a stylesheet to find, and change nothing anywhere else.

## Times: when()

`when(<time>, <zone>, <style>, <format>, <ahead>, <past>)` marks a moment, and each reader gets it in their own zone. Only the time is required.

```sharp
think when(2026-12-25 02:00,UTC)
```

```text
Fri 25 Dec 2026 02:00 UTC
```

- The zone is the one the time is written in, not the reader's. Store every time in one zone, or as `secs()`.
- Styles are `both` (the default), `date`, `time`, `relative` and `countdown`.
- Give a countdown its date as well. It ticks in the portal, but on telnet it stays as it was when the line was sent.
- Name both sides of a countdown: `when(%0,UTC,countdown,,Starts in,Started)` still reads well after the start.
- `timefmt()` in the enactor's zone is finished text. Sent to a room it is right for one player and wrong for the others.
- A table column of `when()` cells sorts by the moment in the portal, with the `"sort"` option.

## Amounts: chart()

`chart(<kind>, <values>, <labels>, <delimiter>, <options>)` takes the numbers and their labels as two lists split on the same delimiter.

```sharp
think chart(bar,15 14 13,Str Dex Con,,{{"width":40,"max":20}})
```

```text
Str ######################### 15
Dex ####################### 14
Con ##################### 13
```

- Give `"max"` when the scale has a top. Without it the longest bar fills the row whatever its value.
- Use `|` as the delimiter when a label can hold a space, and the marked delimiter `%*<|>` with `unmark()` round each label when a player wrote it.
- Write the number that matters beside a `spark`, and give the spark a field, a cell or a line of its own. In the middle of a sentence, a client without UTF-8 gets a row of `#` with no shape.

## Maps and pictures

- `worlddraw(<map>, <x>, <y>, <z>, <radius>, <mark>)` draws the places around a point of a world map in characters. Wrap it in `figure(, <description>, <drawing>, left, <beside>)`: with no address, the drawing goes to those who can see it and the description is read to a screen reader. Put the key in *beside*.
- `gallery(<options>, <item>, ...)` and `lgallery(<options>, <list>, <delimiter>)` show pictures as tiles. An item is an `image()` with its caption right after it.
- Every `image()` has a description that says what the picture shows. The caption already says what it is called.
- `video(<address>, <options>)` needs a `"caption"`, since most clients show nothing else.
- Pictures and clips need the `send_image` power on the object, and the game's `image_hosts` option must allow the address.

## Flowcharts: graph()

`graph()` draws a Mermaid flowchart, or the JSON `graph_json()` writes. Keep Mermaid text in an attribute and read it with `get()`: typed into a function, its square brackets would run as softcode.

```sharp
&ROUTES me=graph LR; T[Town]-->P[The Pier]; P-->|by boat|L[Lighthouse]
think graph({{"syntax":"mermaid"}},get(me/ROUTES))
```

```text
+------+     +----------+     +------------+
| Town +---->| The Pier +---->| Lighthouse |
+------+     +----------+     +------------+
The Pier -> Lighthouse: by boat
```

A terminal gets a line for each node instead of a drawing past twelve nodes or when the drawing does not fit, so give nodes names that read well alone.

## Before you call it done

- Look at the screen at 78, 40 and 24 columns, and in the portal.
- Run it with `SOCKSET screenreader=on`. Anything that only made sense by its place on the screen needs a label.
- Every picture, clip and drawn map has words that say the same thing.
- No width is given, except where a width is part of the design.

The same material with portal pictures is on the docs site: [Arranging a Whole Screen](https://sharpmush.com/guides/arranging-screens/) and [Times, Charts and Pictures](https://sharpmush.com/guides/times-charts-pictures/).
