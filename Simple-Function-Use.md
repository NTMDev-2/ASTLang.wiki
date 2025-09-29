ASTLang supports some simple functions that are useful for quick operations.

Function `FuncCall`:
* **Takes `Function`**
* **`Function` -> Takes a valid `simple function` ASTLang function. A `simple function` is shown below. `Function` returns the output of the given `simple function`, that is `return callable Return {From:Self[Name:"Function"]}`**

`FuncCall` is used to call a `simple function`, not a user defined function. To call and use a user defined function you use `UserFunction`. 

Function `Print`:
* **Takes `Contents`, `End [DEFAULT PrimitiveWrapper('\n') -> {Literal:String["NewLine"]}]`**
* **`Contents` -> Takes a valid object `literal`. Must be defined in some `context` or `value`. If the given object is not a primitive type, the Python memory location for the object will be printed. Returns the exact object to the caller, that is `return callable Return {From:Self[Name:"Contents"], Receiver:Print}`**
* **`End` -> Appends text to the end of `Contents`, the prefix of the variable. Returns nothing.**

Function `Len`:
* **Takes `Var`**
* **`Var` -> Takes a valid object `literal` that can have a determined `length`. An example is `DictionaryAssign`, which creates `Dictionaries`. Returns the exact object to the caller, that is `return callable Return`.**

Function `Max` and `Min`:
* **Both take `Var`**
* **`Var` -> Takes a valid `list` object (most preferably). Returns nothing.**

`Max` and `Min` are good for finding out the greatest a smallest item in a list, while `Len` is good for looping and in general finding the length of a `list`, `dict`, `tuple`, or `string`. `Print` is good for displaying the contents of the variable, like a result.
