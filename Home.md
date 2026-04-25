# Dolfin Programming Language
A general purpose programming language.
    
```  
                    _.                  
                   / |              /|
       .----------|   \---.__.-----/ | 
     (                               /
 ___/    @                         <
(_____/                              \
 \_____________     _______.---.____\ |        
               |   /                 \|
                \ |   
                 -. 
``` 

## Introduction 
Dolfin language has the following properties:
* Minimum surprises. (WYSWYG: What you see is what you get.) 
* Easy to learn
* Easy to read
* Easy to write
* Easy to understand
* Minimizes the cognitive load of the programmer


Dolfin language is at a level higher than C and C++. Its level is similar to Java, Python, Swift and Go. 

## The Dolfin Language Details 

### Data types
TODO: Not ready yet.
* int
* long int
* float
* double
* string
* list

#### Strings
Strings are mutable and they can be changed, inserted, trimmed, etc. 
Strings in Dolfin language are similar to string builders in other languages. They are objects that hold the string and have functions to manipulate the string. They also grow in size when new characters are added or inserted 

string : Unicode strings  

ASCIIstring : ASCII strings.


Unicode strings have getLength() function that gives the number of Graphemes (i.e. whole shapes) in the string.
However if you want to obtain the number of bytes that this string occupies in the memory then you must use getByteArrayLength() function.
Rarely the programmer wants to obtain the total buffer length that is reserved for this string then you must use getbufferLength() function. 


### Logical operators 

* and
* or 
* not

### Mathematical operators 
TODO: Not ready yet.




### Assignments
Rule: Assignments copy the value (or the content) of one variable to another variable 

```
int a =5;
int b=a; // b becomes 5 
a=a+1;   // a becomes 6, b is still 5. 
```

### if statement
Rule: if statements are typed with if-then-else-end keywords. 
```
if a<10 then 
    b=b+1;
else 
    b=0;
end
``` 
Sometimes if statements within other if statements make a ladder like view. Many if and ends within many if and ends, in this situation we use elseif keyword. 

```
if condition then 
    statement;
elseif  
    statement;
else 
    statement;
end
``` 





### functions

Default function behaviour is copy by value. A new copy of the function argument is created so the changes in the function does not effect calling party.  

```
func add(int a, int b)  
    return a+b;
end 

``` 

When passing large arrays to functions they are copied by default. This is a time consuming operation. So the parameter can alternatively defined as shared. In this situation the original argument passing to the function is used within the function and can be changed.

```
func sum(shared list a)  
    return list.sum()
end 

``` 
 


### loop statement
loop statement is an easy way of executing repetitive codes. loop statement is very easy to comprehend.
* loop statement creates less problematic and buggy code. So it is suitable for beginners. 
* loop statement compiles to simpler code so it gives best performance when executed; So it is suitable for algorithms.  

In order to make constant repetitions you can use the following example. This example displays 10 stars:

```
loop 10 do  
    displayStar();
end 
``` 

When you omit the number of repetitions the loop statement can be used to construct an infinite loop. i.e endless loop. 
It is like while(true) loop in C language but simpler. 

```
loop do  
    checkKeyboardPress();
end 
``` 

When you need an index you can indicate it using "with" keyword. The index starts from "0" and ends at "Number of repetitions-1".

``` 
int sum=0;
loop 10 with int i do  
    sum= sum + i;
end 
``` 

When you need the index to start from a number you can initialize the index. 
For example mathematical algorithms usually start with 1 so setting the index to 1 makes the calculations easy.:


```
// Calculate the sum of numbers from 1 to 100
int sum=0;
loop 100 with int i=1 do  
    sum= sum + i;
end 
``` 


```
// Calculate 100 factorial 
int factorial=1;
loop 100 with int i=1 do  
    factorial= factorial*i;
end 
``` 



### for statement
for statement is used to construct complex loops. 

```
for int i=0 while i<10 inc 2 do 
    ....
end
``` 

```
for int i=100 while i>0 dec 1 do 
    ....
end
``` 

Note 1: We do not prefer to use a simpler notation like 0..10 as this 0..10 notation gives a lot of headaches. (You can not understand if 10 is included or not. Reverse counting is a nightmare. Decrement/increment can not be shown easily.)     
Note 2: This kind of for loop is simply a type of while loop that has the advantage of having the index variable locally within the loop body.  
Note 3: This for loop is a simplified version of a C language type of for loop. It does not allow complex statements in increment/decrement part hence easier to compile from the compilers's perspective and easier to understand and with less surprises from the user's perspective.  

### while statement
TODO: Not ready yet.


### print statement
The good old C language does the formatting just in the printed string (i.e. using %s, %d, %c). 
This makes some problems: 
* Sometimes the formatting is not enough when you need complex formatting.
* Sometimes you give the wrong argument and the argument is not suitable to that kind of formatting.
 
Dolfin language wants to "separate the printing task" from "the formatting task". 

This is called "Separation of Concerns" and brings simplicity.

The arguments must be converted to strings and suitably formatted before printing. The print function only accepts string type of parameters. 

```
// Prepare the data strings
string nameStr= "John Doe";
string ageStr= 30.ToString();

// Add the data strings to the main string and print
print("Good Morning \(nameStr), happy birthday, your age is \(ageStr)");
``` 

You can also use "+" operator to connect strings before printing. Example:

```
print("Good Morning \(nameStr),"+ "happy birthday,"+ "your age is \(ageStr)");
``` 



### error handling 
TODO: Not ready yet.

### input/output handling 
TODO: Not ready yet.

### file handling 
TODO: Not ready yet.

### References 
TODO: Not ready yet.
Sometimes it is time consuming to change contents of a variable. 

For example you have a screenMessage variable and you do not want to change its content. You want it to refer to some messages when needed. 
 
For example screenMessage equals "Hello text screen" but you want to change outputMessage to point to "Goodbye Text screen".

In this condition you simply define the screenMessage variable as an alias variable (i.e nickname) that references real variables.  

Example: 


```
// Prepare the data strings
string welcomeMessage= "Welcome to Dolfin programming language example.";
string goodbyeMessage= "Goodbye from Dolfin programming language example.";

alias string screenMessage;

// screenMessage refers to welcome message. 
screenMessage = ref welcomeMessage;

print(screenMessage); // Now prints welcome message 

// screenMessage refers to goodbye message. 
screenMessage = ref goodbyeMessage;

print(screenMessage); // Now prints goodbye message 


``` 







### Parallel execution  
TODO: Not ready yet.

### Functional programming concepts 
TODO: Not ready yet.

### Object oriented concepts 
TODO: Not ready yet.

##### Creating a object
TODO: Not ready yet.

### Command line parameters 
TODO: Not ready yet.
Dolfin does not have a "command line parameters passing function" in its minimum "Hello World" program. 
However it has system defined variables that are holding command line parameters (i.e. argv and argc in C language.)  



## Discussions and Rationales for the Dolfin Language


### if statement
* "then" word prevents parentheses around condition statement.
* Typing "{" and "}" on an standard keyboard is hard as it requires altgr+ key combinations.


### mutable/ immutable concept 
In Dolfin Language everything is mutable. In fact there is not a mutable or immutable concept in the language.
All assignments are "by value". In order to make a variable constant you simply put a const keyword in front of the variable.
For functions also Dolfin uses a "Pass by value" concept. In order to pass the reference (i.e. for large objects) you put the shared keyword in front of the variable.     

### strings
Dolfin strings are mutable. This is similar to string builder or string buffer concepts in other languages. 
When you assign a string variable to another string variable the string content is simply copied. 
This is suitable with out "least surprise" rule and WYSWYG (What You See Is What You Get) rule. 
If you want a string not to change during the program execution you simply put a const keyword in front of string definition. 

   


  