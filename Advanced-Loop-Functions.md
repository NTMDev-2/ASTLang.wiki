These loops functions are for more advanced developers and needs.

Function `EnumerateObjects`:
* **Takes `Iterable`, `Start [DEFAULT PrimitiveWrapper(0) -> {Literal:0}]`**
* **`Iterable` -> Takes `type iter` of any valid iterable. Returns the exact iterable given to the argument, `return Iterable`.**
* **`Start` -> Takes a valid `Integer` object or defaults to 0.**

`EnumerateObjects` is useful when printing the index and item in a list is needed. Note that `Start` determines the start of the index that `EnumerateObjects` should begin counting at.

Function `Break` and `Continue`:
* **Function `Break` takes `ExitMessage [DEFAULT str() -> {Literal:EmptyString}]` and Function `Continue` does not take any arguments**
* **`ExitMessage` -> Takes a valid `String` object to output when `Break` is called INSIDE a `Loop` object.**

`Break` and `Continue` can only be called inside a loop. `Break` exists the loop with an optional `ExitMessage`, and continue skips over an iteration. `Continue` is useful when put inside a `IfCondition`. 