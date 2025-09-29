Conditionals can be useful for determining how you want your code to execute. 

Function `IfCondition`:
* **Takes `Expression`, `Body`, `ElseBody [DEFAULT ("ObjNONE()")]`, `Elif [DEFAULT ("ObjNONE() -> {Literal:_None_})]`**
* **`Expression` -> Takes a valid expression and then returns the `Boolean` result of that expression to the `IfCondition` caller. Returns `return Boolean`, and result is `["True", "False"]`**
* **`Body` -> Takes a list of ASTLang functions to be executed if `Expression` returns `["True"]`. If not, the interpreter checks for an existing `ElseBody` argument. Returns `return Call