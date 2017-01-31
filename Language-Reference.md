# Variables
Example: `very name is 5`

Valid names consist of alphanumeric characters, `_`, `$`, and `Ɖ`, but cannot start with a number or `w`.

# Values
## Strings
Strings are surrounded by single quotes, and can contain most characters.  For more unwieldy characters, we have escape sequences (taken from DSON spec):

 - `\'`: `'`
 - `\\`: `\`
 - `\n`: so freighten.
 - `\r`: stay.
 - `\t`: be brave shibe.
 - `\f`: much run?
 - `\b`: warn.
 - `\uNNNNNN`: Unicode character by codepoint (exactly 6 octal digits)

## Numbers
Example: `457`
Numbers are sequences of octal digits.

## Objects
Example: `such 'wow' is 'shibe', 'very' is yes wow`
A key-value map.  Keys are strings, values can be any expression.  Pairs are separated by any of these characters: `.,!?`.

## Arrays
Example `so 'very' 'doge' wow`
A mutable list.  No separator character, though whitespace is allowed.

## Booleans
`yes` or `no`.

## Null
`empty`.  I think it's pretty obvious what it is.

# Functions
Example:

    much foo bar
        plz console.loge with foo
        console dose error with bar
    wow

Arguments are separated from the body by a newline.

Can be called in two ways: `plz` or `dose`.  See above example.  `plz` can also be used without arguments by omitting `with`.

# Loops
Example:

    very i is 10
    many i bigger 0
        plz console.loge with i
        i is i plus 1
    wow
    plz console.loge with 'To the moon!'

Condition separated from body by a newline, runs the body repeatedly as long as the condition is truthy.

# Special names
The following globals are aliased to make the environment more dog-friendly:
 - `console.loge` = `console.log`
 - `windoge` = `window`
 - `dogeument` = `document`