Some simple math functions. Note that trigonometry and advanced math functions are coming soon. (Post-Milestone, ASTLang 32)

Function `Abs`:
* **Takes `Val`**
* **`Val` -> Takes a valid numerical object. Returns the exact value given to the argument, that is `return Integer`**

`Abs` is good for returning the absolute value of something. 

Function `Power`:
* **Takes `Base`, `Exp`**
* **`Base` -> Takes a valid numerical object. Is the base of an exponential equation. Does not return anything.**
* **`Exp` -> Takes a valid numerical object. Is the power of an exponential equation. Does not return anything.**

`Power` is good for exponents.

Function `Sum`:
* **Takes `Var`**
* **`Var` -> Takes a valid `list` object (preferably). Returns the exact value given to the argument back to the caller, that is `return callable Return {From:Self[Name:"Var"], Receiver:Sum}`**

`Sum` is extremely useful when wanting to find the total of a numerical list.

Function `Round`:
* **Takes `Flt`, `DecPoints`**
* **`Flt` -> Takes a valid `float`. Returns the exact value given to the argument (as a float) back to the caller, that is `return callable Return {Literal:Float}`**
* **`DecPoints` -> Takes a valid `integer`. Restricts the amount of decimal points to be rounded to when the interpreter rounds `Flt`. Does not return anything.**

`Round` is good for calculating tax, for example when rounding digits is necessary. Also, note that `Round` follows the round up if greater than 4 rule.