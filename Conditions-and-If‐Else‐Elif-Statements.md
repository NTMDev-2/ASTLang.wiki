Conditionals can be useful for determining how you want your code to execute. 

Function `Boolean`:
* **Takes `Bool`**
* **`Bool` -> Takes the string type of booleans `True` and `False`, returns them exactly as defined, that is `return Return {Reciever:Condition}`**

Function `IfCondition`:
* **Takes `Expression`, `Body`, `ElseBody [DEFAULT ("ObjNONE")]`, `Elif [DEFAULT ("ObjNONE -> {Literal:_None_})]`, `ElifBody [DEFAULT ("ObjNONE -> {Literal:_None_})]`**
* **`Expression` -> Takes a valid expression and then returns the `Boolean` result of that expression to the `IfCondition` caller. Returns `return Boolean`, and result is `["True", "False"]`**
* **`Body` -> Takes a list of ASTLang functions to be executed if `Expression` returns `["True"]`. If not, the interpreter checks for an existing `Elif` argument, then `ElifBody`. Returns `return callable Return`, results to `return Result [if {Expression:["True"]}]`**
* **`Elif` -> Takes a valid conditional statement that evaluates if `Expression` evaluates to `["False"]`.**
* **`ElifBody` -> Takes a list of ASTLang functions to run if `Elif` evaluates to `["True"]`. If not, interpreter checks for `ElseBody` to run. If `ElseBody` does not exist, interpreter prioritizes `ElifBody` as `ElseBody`. Returns `return callable Return`, results to `return Result [if {Expression:["False"} and {Elif:["True"]}]`.** 
* **`ElseBody` -> Takes a list of ASTLang functions to run if `Expression` and `Elif` both evaluate to `["False"]`. Must be a list with items to actually run. Cannot be empty (`[]`).**

Function `Condition`:
* **Takes `Right`, `Operator`, `Left`**
* **`Right` -> The `right hand side` of a condition. Returns exactly what was given to the argument, `return Return`.**
* **`Operator` -> The `operator` of the condition. Operator takes `["==", "!=", ">=", "<=", ">", "<"]`. `Operator` returns the exact string type it was given, as `return Node -> ["Content"]`**
* **`Left` -> The `left hand side` of a condition. Returns exactly what was given to the argument, `return Return`.**

These two functions are useful for designing an `If-Condition`.

Function `Logical Operation`:
* **Takes `Left`, `Op`, `Right`**
* **`RightOp` -> The `right hand side` of a logical condition. Returns exactly what was given to the argument, `return Return`.**
* **`Op` -> The `operator` of the condition. Operator takes `["and", "or", "not", "contains"]`. `Op` returns the exact string type it was given, as `return Node -> ["Content"]`**
* **`LeftOp` -> The `left hand side` of a logical condition, unless `Op` evaluates to `["not"]`. Returns exactly what was given to the argument, `return Return`, and if `Op` evaluates to `["not"]` `LeftOp` is ignored and does not return anything.**

Function `AnyCondition` and `AllCondition`:
* **Takes `Condition`**
* **`Condition` -> Takes a list or singular condition that then returns `return any ["Condition"]` or `return all ["Condition"]`, respectively.**

These next 3 functions are better for more advanced conditions and different needs.


