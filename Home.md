# Description
The aim when creating Jiahu Script was to have a scripting language that would be able to be embbeded into an application. The initial use case was in complexe mail merge type functionality but this has been expanded to include filtering and a rules based engine.

The Jiahu Script has the basic constructs of a language like C# but you are able to additionally provide external functions and objects to be used. This allows the calling application to pass in data that the script can then process.

Jiah Script was written in C# and uses the parsing engine ANTLR4.

# Key Words
* bool 
* string 
* int 
* decimal 
* date
* datetime
* object
* function
* void
* print
* if
* else
* while
* switch
* case
* default
* return
* foreach
* break
* in
* false
* true

# Usage 
## Example 1
````javascript
int count = AddTwoValues(1,5)

int AddTwoValues(int a, int b)
{
    return a + b
}
`````

## Example 2
````javascript
string name = "David" & " " & "Michael"
````

## Example 3
````javascript
foreach(int number in {1,2,3,4})
{
   if (number == 2)
   {
      print("The number is " & number)
   }
}
````

## Example 4 
````javascript
string[] names = {"david", "tim", "bob"}

foreach(string name in names)
{
   print(names)
}
````

_More to come_

***

# External Functions
##Description
This allows you to create out of the box functions to be used by the script. These are .net functions and use attributes to allow compile time checking and description.

## Example
````
[Function("ToUpper", "Text", "Will change text to uppercase.")]
[Parameter(1, "text", typeof(string))]
[ReturnType(typeof(string))]
public class ToUpperFunction : FunctionBase
{
    public override object Eval(string functionName, object[] parameters)
    {
        CheckParametersAndThrowOnMissMatch(parameters);
        return parameters[0].ToString().ToUpper();
    }
}
````