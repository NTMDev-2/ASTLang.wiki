When using loops, `iterable` and `body` statements must be given.

Function `Loop`:
* **Takes `LoopType`, `Iterable`, `Body`, `Expression`, `ControlVar`**
* **`LoopType` -> ["for", "while"] as available options, returns _None_**
* **`Iterable` -> `type iter` (any iterable) must be given to this argument, unless `LoopType` is ["while"] which then `Iterable` returns _None_.**
* **`Body` -> Accepts a list with valid ASTLang code inside. As usual, each code `node` must be separated by
a comma. Body must be given, or can be left as an empty list `[]`. Body returns `return callable Return`.**
* **`Expression` must be given as a valid conditional statement if `LoopType` is ["while"], and `Expression` returns `return callable Condition`. If not, `Expression` returns _None_.**
* **`ControlVar` -> Accepts a variable of any name to be the `iterable result` variable. `Iterable` must exist and `Loop` must be able to iterate through it.**

A loop is useful when you want to repeatedly execute the same task. 

Function `Range`:
* **Takes `BoundMin`, `BoundMax`, `Step [DEFAULT: PrimitiveWrapper(1) -> {Literal:1}]`**
* **`BoundMin` -> Takes a valid `Integer` object to be the `minimum` value for `Range`.**
* **`BoundMax` -> Takes a valid `Integer` object to be the `maximum` value for `Range`.**
* **`Step` -> Takes a valid `Integer` object to be the `step` of which the interpreter should
increase `BoundMin` towards `BoundMax` by.**

Function `Range` returns a Python `list` object, which is a valid iterable. Very useful for simple loops using `Loop`.
