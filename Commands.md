Since I don't want to bring Unicode characters in before even deciding on the ASCII characters, the first commands here will be ASCII characters (in order of importance).

# Built in functions
## Super important things (subsection 1)

### Things you will need everywhere

#### `"`

Defines a string literal. This is one of the two places that ! is allowed (check the readme for the definition of !).

#### `#`

Ends any line of code, and anything after is treated as a comment. This is the other place that characters in ! can appear, and the ONLY other place that ! characters can appear. If you want them elsewhere, well, tough: go use another language.

#### `(` and `)` (ft. `[`, `]`, `<` and `>`)

Each of these pairs of brackets do a whole lotta things. To list them all:

Defines things: `?(....)` for a if loop, `$(....)` for a function, `?[...]` for a while loop and `?<...>` for a case statement.

Defines tuples: `(...)`; lists: `[...]`; and dictionariess: `<...>`

Seperates statements in math: `(...)*(...)+(...)

## Things that can do math (subsection 2)

#### `+` 
When used on a number: adds it to itself if it is the only argument provided, else adds its two arguments together.

When used on a string: concatenates the left string with the right string (if either of these parameters is empty, defaults to the empty string.

When used on a list, set, or tuple: appends the value(s) to the list/set/tuple (will be casted to the correct type by the interpreter.

When used in a conditional: OR - ?(...+...)
#### `-`

When used on a number: subtracts it from itself if there is one number (useful to zero a variable in two bytes, else subtract right from left)

When used on a list, set, tuple or string: removes all instances of the right from the left - defaults to whitespace on a string.

#### `*`

When used on a number, list, set or tuple - multiplies every element by the right number.

When used in a conditional: AND - for example `?(...*...)`