# Dolfin Programming Language
A general purpose programming language.

![alt](https://www.shutterstock.com/tr/image-vector/illustration-cute-dolphin-animal-isolated-2493422179?trackingId=e2591788-b96d-4c5d-b065-4b95516c29f0&listId=searchResults)

## Introduction 
Dolfin language has the following properties:
* Easy to read
* Easy to write
* Easy to understand
* Minimizes the cognitive load of the programmer
* Minimizes surprises.

Dolfin language is at a level higher than C and C++. Its level is similar to Java, Python, Swift and Go. 

## The Dolfin Language Details 

### if statement
Rule: if statements are typed with if-then-else-end keywords. 
```
if a<10 then 
    b=b+1;
else 
    b=0;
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





  