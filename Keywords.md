This contains all current Keywords native to the interpreter.
***
### Rand
`Rand[min: number?][max: number?]`
Wrapper for the Lua `math.random` function.
***
### Time
`Time`
Wrapper for the Lua `os.clock` function.
***
### Self
`Self`
Returns the running code as a string.
***
### RealTime
`RealTime`
Wrapper for the Lua `os.time` function.
***
### Length
`Length[string: string]`
Returns the length of `string`
***
### Magnitude
`Magnitude[x: number | list][y: number?][z: number?]`
Returns the magnitude `math.sqrt(x * x + y * y + z * z)` of a vector.
***
### Unit
`Unit[x: number | list][y: number?][z: number?]`
Returns the [Unit Vector](https://en.wikipedia.org/wiki/Unit_vector) of a vector.
***
### Size
`Size[table: list | dict]`
Returns the length of `table`.
***
### Find
`Find[list: list][data: any]`
Finds the index of the first occurrence of `data` in `list`.
***
### Sub
`Sub[string: string][start: number][finish: number]`
Wrapper for the Lua function `string.sub`.
***
### Swap
`Swap[data: string | list]`
Converts string into list of bytes and vice versa.
***
### Abs
`Abs[number: number]`
Wrapper for the Lua function `math.abs`.
***
### Asin
`Asin[number: number]`
Wrapper for the Lua function `math.asin`.
***
### Atan
`Atan[number: number]`
Wrapper for the Lua function `math.atan`.
***
### Cos
`Cos[number: number]`
Wrapper for the Lua function `math.cos`.
***
### Cosh
`Cosh[number: number]`
Wrapper for the Lua function `math.cosh`.
***
### Deg
`Deg[number: number]`
Wrapper for the Lua function `math.deg`.
***
### Rad
`Rad[number: number]`
Wrapper for the Lua function `math.rad`.
***
### Sin
`Sin[number: number]`
Wrapper for the Lua function `math.sin`.
***
### Sinh
`Sinh[number: number]`
Wrapper for the Lua function `math.sinh`.
***
### Tan
`Tan[number: number]`
Wrapper for the Lua function `math.tan`.
***
### Tanh
`Tanh[number: number]`
Wrapper for the Lua function `math.tanh`.
***
### Btan
`Btan[number: number]`
Wrapper for the Lua function `math.atan2`.