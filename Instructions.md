This page lists all of the current instructions native to the Interpreter.
***
### reset
`reset`
Resets variables, loop stack and settings.
***
### goto
`goto[line: number]`
Sets the program counter to `line`.
***
### errmode
`errmode[mode: number]`
If set to 0, disregards any error produced.
***
### for
`for[list: list]`
Loops through `list`, setting Z each iteration.
***
### endloop
`endloop`
Ends a `for` or `loop` instruction.
***
### insert
`insert[list: list][data: !list | !dict][position: number?]`
Inserts `data` into `position` (end of list if nil) of `list`.
***
### remove
`remove[list: list][position: number]`
Removes value in `position` from `list`. If `position` is 0, it removes the last value. If `position` is -1, it removes the first value.
***
### loop
`loop[iterations: number]`
Loops section of code `iterations` times, does not set the Z value.
***
### if
`if[a: any][comparator: comparator][b: any]`
Compares `a` to `b` with `comparator`. If the outcome is true then continues; if not the program jumps to `else`, if not then `end`.
***
### print
`print[value: any]`
Prints `value` in string form to the console.
***
### else
`else` Jumps the program counter to the next `end` instruction.
***
### end
`end` `if` and `else` jump here when criteria is met.
***
### leapto
`leapto[lines: number]`
Increments the program counter by `lines`, can be negative.
***
### sweep
`sweep[list: list][data: any]`
Removes any instance of `data` inside `list`.
***
### affix
`affix[string: string][data: any]`
Appends `data` onto `string`.
***
### dict
`dict[dict: dict][data][key]`
Sets `key` in `dict` to `data`.