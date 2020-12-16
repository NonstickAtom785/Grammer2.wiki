## Conditional

| Name            | Description |
|:--------------- |:----------- |
|  If  condition          | If the expression following is not `0`, the line following it will be executed. The line is skipped if it is `0`. Conditions are computed to the next newline. For example, you can have `→` and `:` in an `If` statement in Grammer. Adding a `!` to the begging will reverse the effect.
|  Then                   | This is similar to `If` except if the statement results in `0`, any code between and including `Then` and `End` will be skipped. This works like the TI-BASIC command.
|  Else                   | This is similar to `If-Then`, except if the condition is non-zero, only the code between `Then` and `Else` is executed, otherwise the code between `Else` and `End` is executed.
|  While <condition>      | Executes what is between `While...End` so long as the condition is non-zero. Adding a `!` to the begging will reverse the effect.
|  Repeat <condition>     | Executes what is between `Repeat...End` and continues to do so as long as the condition is zero. Adding a `!` to the begging will reverse the effect.
|  For                    | The arguments for this are `For Var,Start,End`. `Var` is the name of a var, `Start` is the starting value to load to the var. `End` is the max value to load to the var. Executes the loop, incrementing the variable each time until Var=End
|  For iter               | The arguments for this are `For <iterations>`. `<iterations>` is how many times the loop will execute the code. This is useful if you need it to loop without actually affecting a variable.
|  Pause If               | This will pause so long as the condition is true for example, to pause until a key is pressed you can do `Pause If !getKey`. See note above on `If `.
|  Local vars             | This starts a block in which a defined list of variables is preserved. For example, in `Local A,B,C: <<code>> :End`, no matter what `<<code>>` does to A,B, and C, they will be restored when the `End` is parsed.
