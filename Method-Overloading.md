## Definition
The ability to create multiple methods of a class that share the same name of the class but have different parameter lists. 
## Purpose
Method overloading allows a single method name to perform different tasks based on the parameters provided. It can be used to create multiple constructors, the one that matches the parameter list is called. 
## Code Example
```
Class Employee
{
   int ID;
   string name;
public:
   //same name, different parameter lists
   Employee();
   Employee(int, string);
}
```
