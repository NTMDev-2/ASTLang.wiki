Using `Switch` is good when long chained `IfConditions` are needed. `Switch` provides better organization and is more concise. 

Function `Switch`:
* **Takes `Scenarios`, `SwitchVar`, `Default [DEFAULT ("ObjNONE -> {Literal:None})]`**
* **`Scenarios` -> Takes a list of `Scenario` objects (aka `case`). Returns the corresponding boolean values of each `Scenario` object, then sends them back to the caller (`Switch`), that is `return Boolean {From:["Scenario"], Receiver:Switch}`**
* **`SwitchVar` -> Takes an existing variable to match against `Scenarios`. Does not return anything.`**
* **`Default` -> Takes a list of valid ASTLang functions if no `Scenario` case matches. Returns the output of what was given in the `body`, that is `return callable Return`.**

Function `Scenario`:
* **Takes `Var`, `Body`, `Fallthrough [DEFAULT ("PrimitiveWrapper(False) -> {Literal:False}")]`**
* **`Var` -> Takes a valid and existing object to be matched by `SwitchVar`. Returns the exact object given to the argument, that is `return callable Return {From:["Self{Name:Var}"], Receiver:["Switch{Name:SwitchVar}"]}`**
* **`Body` -> Takes a list of valid ASTLang functions to run if `Var` matches `SwitchVar`. Returns the output of the functions in body, that is `return callable Return`.**
* **`Fallthrough` -> Falls through multiple cases that evaluate to the same `Body`. Note from author: Unsure if this is true.**