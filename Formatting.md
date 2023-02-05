## Indentation

Indentation uses a single tab character for each scope when possible, else 4 spaces.

```lua
local function doSomething()
	return otherFunction() -- ok
end
```


```lua
local function doSomething()
    return otherFunction() -- ok
end
```

## Quotes

Use single quotes.

### Multiline

Still use single quotes, but try to avoid `\n` when possible because of readability.

Preferred:
```lua
local str = 'Wow line 1\
Line 2\
Line 3\
4 lines?!' -- ok
```

Ok but avoid when possible:
```lua
local str = 'Wow line 1\nLine 2\nLine 3\n4 lines?!' -- also technically ok
```

### Escapes

Still use single quotes. Should you need to escape, use \
```lua
local something = 'Bob\'s noun is adjective.'
```

### String interpolation

When it is efficient, use string interpolation over string.format.
```lua
local greeting = `Hello {player.Name}!`
```

> When is it inefficient?

An example of an inefficient use of string interpolation is when you would be repeatedly creating a new formatted string on the fly (namely when it comes to reusability, so reuse strings when possible).

For example, the following would be favourable:
```
local COLOUR_STRING = 'The colour is %s!'

for i = 1, 10 do
    label.Text = COLOUR_STRING:format(colour)
end
```

When compared to
```
for i = 1, 10 do
    label.Text = `The colour is {colour}!`
end
```

# Grammar
When to use UPPER_SNAKE_CASE:
- First-level constants.

When to use camelCase:
- Variable and function names,
- Private properties,
- Methods and library functions that do that not take self.

When to use PascalCase:
- Methods that require self.
- Public properties.