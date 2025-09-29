Function `Variable`:
* **Takes `Name`**
* **`Name` -> Must be given a valid string type name of an existing variable. Returns `callable Variable ["Var"]`
to the caller of the function. If the given `Name` does not exist, Python `Exception` `KeyError` is raised.** 

Useful for getting the contents of a variable. Note that this does not automatically print the variable contents to the console, but instead gets the contents for another function's individual arguments to use. 