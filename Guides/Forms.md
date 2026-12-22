# Forms: Asking a Player Several Questions

A form asks a player several questions at once: an application, a sign-up, a report. The web portal draws boxes and a button. Every other client is told to type `@fill <id>`, which asks the same questions one at a time. The game checks the answers either way, then runs your code.

An older game may not have forms. `help form()` on the game says whether it does. The [sign-up form](../Examples/Sign-up%20Form%20Example.md) is a complete example.

## The functions

| Call | What it does |
|---|---|
| `formtrigger(<options>, <obj>/<attr>, <button>, <field>, ...)` | Runs an attribute when the form is sent, as `@trigger` runs one |
| `form(<options>, <command>, <button>, <field>, ...)` | Runs a command, as if the player typed it |
| `field(<kind>, <label>, <choices>, <options>)` | One question |

Use `formtrigger()` when your code stores the answers. Use `form()` when a command that does the job already exists.

In both, `%0` to `%9` are the answers in the order of the fields, and `%#` is the player who sent the form. A form has one to ten fields.

## Fields

| Kind | For | Answer your code gets |
|---|---|---|
| `text` | A name or a title | The line as typed |
| `long` | Several lines | The text as typed, with its line breaks |
| `number` | An amount | A whole number |
| `choice` | One of a known list, split by `\|` | The choice, or its entry in `"values"` |
| `check` | A yes or no | `1` when ticked, `0` when not |

- Prefer `choice` and `number` to `text`: they cannot be answered wrongly by mistake.
- `"required"`, `"min"` and `"max"` are enforced by the game. On text, `"max"` counts characters.
- `"values"` separates what is stored from what is shown: `field(choice,Shift,Dawn|Dusk,{{"values":"dawn|dusk"}})`. The words can change later without breaking the code.
- `"value"` is what the field starts with. Fill it from storage, and one form both creates and edits.
- Put anything the player must know in the label or in `"hint"`. A `"placeholder"` is shown only in the portal and goes away as they type.
- Build the options with `json()` when a value is computed, so a quotation mark in it does not break them: `field(text,Motto,json(object,value,json(string,%0)))`.

## Checking an answer

`"check":"me/<attribute>"` runs an attribute with the answer as `%0` and the player as `%1`. An empty result accepts. Anything else is shown to the player as the reason, and nothing runs.

```sharp
&FUN`CHECK`NAME Watch Desk=if(filterbool(FUN`IS`TAKEN,lattr(me/DATA`*),%b,%b,%0),That name is already on the roll.)
```

The check runs when the form is sent, and `formtrigger()` queues its attribute after that, so two forms sent at the same moment can both pass. Where the answer must be unique, check again just before storing it:

```sharp
&DO`JOIN Watch Desk=@break u(FUN`CHECK`NAME,%0)=@pemit %#=notice(WATCH,u(FUN`CHECK`NAME,%0),error);<store the answers>
```

## Answers are data

The answers arrive as typed and are not evaluated. Keep it that way:

- Store them with `&<attribute> <object>=%0`, and read them with `get()`. Never pass them to `u()` or `s()`.
- In a table of answers, split on a marked delimiter such as `%*<|>` and put `unmark()` around each one, since a player can type a `|`.

## Who may send it

Showing a form to one player does not stop another from sending it. Anyone who learns the id can type `@fill` with it.

- Give a staff form a lock: `"lock":"FLAG^WIZARD"`.
- Check `%#` in the attribute it runs too, when the answer depends on what the form is about.
- A form can be sent long after it was shown. Check that what it is about still exists.

## Errors

| Answer | Cause |
|---|---|
| `#-1 FORM FIELDS COME FROM FIELD()` | An argument after the button is not a `field()` |
| `#-1 UNKNOWN FIELD KIND` | The kind is not one of the five above |
| `#-1 VALUES MUST MATCH CHOICES` | `"values"` and the choices have different lengths |

The same material with portal pictures is on the docs site: [Forms Players Fill In](https://sharpmush.com/guides/fill-in-forms/).
