## Where to Begin
Wordy code must written inside a `.w` file. 

## Variables

Variables in Wordy can be assigned any object of any type at any time. (Hence dynamic typing)

To declare a variable, the `let` keyword must be used as such:
```
let a = 10;
a = "hello";
```

All Wordy variables are gloablly referrable.

## Functions
Function declarations in Wordy require the `function` keyword as such:
```
function func_name(){
  //Creates a function with the name "func_name"
}
```

To create a function with parameters, simply type:
```
function func_name(a, b){
  //Creates a function with the name "func_name" and parameters "a"and "b"
}
```

Functions declared outside of classes are globally accessible. 

## Classes
Classes in Wordy allow for the creation of custom data types. Classes can extend only one class. All Wordy Classes inherit from [java.lang.Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

To create a class in Wordy, the `class` keyword must be used followed by the class name:

````
class ClassName{
  //this is class named  "ClassName"
}
````

To create a class in Wordy that extends another class:
```
class ClassName : ParentClass{
  //ClassName now is a child of ParentClass
}
```

To define a constructor for a class, create a function whose name is the class without the `function` keyword:
```
class ClassName : ParentClass{
   //constructor for ClassName
   ClassName(){
  
   }
   
}
```
To call a constructor of a parent class, simply use the `super` keyword:
```
class ClassName : ParentClass{
  //constructor for ClassName
  ClassName(){
    //calls the constructor of ParentClass with one argument and passes it 
	//the integer 10
    super(10);
  }
}
```
The `super` keyword can also be used to refer to variables of the parent instance.

Functions declared within the scope of classes are tied to instances of that class. They can only be called by referring to instances of that classes.

## Loops
Loops in Wordy take on two forms: `while` and `for` loops

To create a `while` loop that counts from 0 to 10:
```
let a = 0;
while(a <= 10){
  println(a);
  a = a + 1;
}
```

The `for` loop equivalent of this is:
```
for(let a = 0 ; a <= 10; a = a+1){
  println(a);
}
```

## Conditionals
`if` , `else` and `else if` statements comprise the conditional control flows of Wordy.

We can modify our code in the Loops section so that it prints whether a number is even or odd:

```
for(let a = 0 ; a <= 10; a = a+1){
  if( a % 2 == 0){
    println("This is even: "+a);
  }
  else{
    println("This is odd: "+a);
  }
}
```