# Replace

This module adds two new commands,
used for dynamically building and running commands.

## Replacements

We can use the new `execute replace` subcommand to replace a variable in the following command.
In this command, we reference it using a `$` before it.
For example,
```
execute replace my_score score @s foo run eval say $my_score
```
acts very similar to a
```
tellraw @a {"score":{"name":"@s","objective":"foo"}}
```

Replacements are stored in `execute` context,
just like `as` and `at`. This means, if we
```
execute replace ... run function ...
```
we can use replacements inside the function!

What is this mysterious `eval`? This command simply takes in a command and *doesn't parse it*
- if replacements were parsed, they'd result in many syntax errors.
Note, replacements only occur inside an `eval`.

For example, a simple add function could be

```
scoreboard objectives add global dummy
eval scoreboard players set #a global $a
eval scoreboard players add #a global $b
execute replace result score #a global run eval say $result
```

and would be called

```
execute replace a ... replace b ... run function foo:add
```


## Commands

- `eval <command>`, a command which simply runs another command
  dynamically, not performing datapack-time load checks. Useful for
  using replacements inside a function.
- `execute replace <variable> <text|score|data> ...`, an execute subcommand that sets replacements in the
  context.
  
## Types of replacement

### `text`
This accepts a JSON text component,
evaluates it,
flattens it,
then sets the variable to the result.
```
execute replace command text {"text":"say Flattened!"} run eval $command
```

### `data`
This accepts an nbt location and path,
using the same format as `data get`.

After the path, there's an `<interpret>` field which acts like the one in text components.
```
execute replace pos data entity @s Pos false run eval say I'm at $pos.
```

### `score`
This takes in a score
(in the same format as `scoreboard players get`)
and sets the variable to it.
```
execute replace my_score score @s foo run eval say My score is $my_score.
```

## A note on syntax highlighting
Unfortunately, after an `eval`,
syntax highlighting (in chat or in whatever editor you use)
will stop working - there's no way the game can infer what sort of things the variables will be expanded to.