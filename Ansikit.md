Ansikit is an ANSI code library, it makes it so you just have to write simple functions instead of making a big mess trying to make your prompt blue :)  
It's a port of a Node.js library by the same name ([which is made by me, sammy](https://github.com/Luvella/AnsiKit)).  
To require:  
```lua
local ansikit = require 'ansikit'
```

# Functions
### AnsiKit.format(string)

Formats `string`, replacing `{keys}` with appropriate color codes.

#### Example
```lua
print(ansikit.format '{blue}blue text hello {green}im green{reset}')
```