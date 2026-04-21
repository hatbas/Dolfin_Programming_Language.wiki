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
* Easy to learn
* Easy to read
* Easy to write
* Easy to understand
* Minimizes the cognitive load of the programmer
* Minimizes surprises. (WYSWYG: What you see is what you get.) 

Dolfin language is at a level higher than C and C++. Its level is similar to Java, Python, Swift and Go. 

## The Dolfin Language Details 

### assignments
Rule: Assignments copy the value (or the content) of one variable to another variale 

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

   


  