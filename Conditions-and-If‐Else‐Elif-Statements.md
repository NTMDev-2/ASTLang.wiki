Conditionals can be useful for determining how you want your code to execute. 

Function `IfCondition`:
* **Takes `Expression`, `Body`, `ElseBody [DEFAULT ("ObjNONE")]`, `Elif [DEFAULT ("ObjNONE -> {Literal:_None_})]`, `ElifBody [DEFAULT ("ObjNONE -> {Literal:_None_})]`**
* **`Expression` -> Takes a valid expression and then returns the `Boolean` result of that expression to the `IfCondition` caller. Returns `return Boolean`, and result is `["True", "False"]`**
* **`Body` -> Takes a list of ASTLang functions to be executed if `Expression` returns `["True"]`. If not, the interpreter checks for an existing `Elif` argument, then `ElifBody`. Returns `return callable Return`, results to `return Result [if {Expression:["True"]}]`**
* **`Elif` -> Takes a valid conditional statement that evaluates if `Expression` evaluates to `["False"]`.**
* **`ElifBody` -> Takes a list of ASTLang functions to run if `Elif` evaluates to `["True"]`. If not, interpreter checks for `ElseBody` to run. If `ElseBody` does not exist, interpreter prioritizes `ElifBody` as `ElseBody`. Returns `return callable Return`, results to `return Result [if {Expression:["False"} and {Elif:["True"]}]`.** 
* **`ElseBody` -> Takes a list of ASTLang functions to run if `Expression` and `Elif` both evaluate to `["False"]`. Must be a list with items to actually run. Cannot be empty (`[]`).**

Function `Condition`:
* **Takes `Right`, `Operator -> ["`, `Left`**
* `Right` -> The `right hand side` of a condition. Returns exactly what was given to the argument, `return Return`.
* `Operator` -> The `operator` of the condition. 