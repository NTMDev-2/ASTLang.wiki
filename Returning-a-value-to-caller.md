When you want to return a value to a caller, using `Return` is the best way to achieve it. 

Function `Return`:
* **Takes `Value`**
* **`Value` -> Takes a valid object to be returned. Returns the exact argument given to caller, not itself. That is `return Return {Receiver:["caller"]}`. Note that all functions in ASTLang have a hidden `{Receiver}` attribute.**

This is usually used in defining custom functions using `DefineFunction`.