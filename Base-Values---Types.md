Base values / types are values that don't have a defined or set value.

Function `ObjNONE`:
* **Does not take any arguments**
* **Returns `return NoneType`**

`ObjNONE` returns Python `NoneType` when called. It usually is used as a placeholder variable or to symbolize something is not there or does not exist. It is used when calling `InitVariable` or can be manually assigned to a variable.

Function `PrimitiveWrapper`:
* **Takes `V`**
* **`V` -> Takes any primitive type and then returns it as exactly defined. Returns `return Return`**

`PrimitiveWrapper` is used when assigning default values to an argument inside `ASTLang.py`. Also it can be used when the current type of variable is not known since `PrimitiveWrapper` takes any type of variable given to it as long as the variable exists. Note that `PrimitvieWrapper` does accept `NoneType` or `ObjNONE` as a argument.

Function `Exit`:
* **Takes `Code [DEFAULT ("PrimitiveWrapper(0) -> {Literal:0}")`**
* **`Code` -> Takes a valid integer and then exits the IDE with that exit code. Calls Python function `system.exit({code})` to perform the IDE termination. If no exit code is given, IDE defaults to 0.**

Function `DisplayContext`:
* **Does not take any arguments**
* **Outputs `context`, which is the internal memory hash map for storing all variables and their `["contents"]` or `return type`. Useful for debugging.**