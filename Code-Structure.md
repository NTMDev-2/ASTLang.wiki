When coding in ASTLang and many other coding languages, there is a specific code structure and syntax that should be followed to produce desired results. 

```
Module(

)
```
_Start any project with **`Module`**_

```
Module(
  Function1(),
  Function2(),
  Function3()
)
```
_Separate each function inside **`Module`** by a comma, except for the last one. Every function should have opening and closing parenthesis._

```
Function1():
Parameter1={},
Parameter2={},
Parameter3={}
```
_Separate each parameter inside **`Function1`** by a comma, except for the last one._

```
MultiStatementParameter = 
[Function1(), Function2(), Function3()]
```
_When a Multi-Statement Parameter is needed (like **`Body`** in **`Loop`**), create a list using open and closed square brackets, then add your functions. As usual, space each function by a comma except for the last one._