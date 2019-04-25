# Design Patterns and OOP in R6

The purpose of this page is to document our R6 snippets and workarounds used for common design patterns and other OOP methods. If this is large and detailed enough, it will be transferred to a new repository, focusing on clean write-ups of design patterns in R6. Below we give the common name to the method, description, our workaround/implementation and where possible a code snippet. We refer to Design Patterns: Elements of Reusable Object-Oriented Software (Gamma et al., 1994) for full details of these patterns.

***

## Abstract Classes

Abstract classes are classes that cannot be instantiated. They are useful for defining hierarchical structures and inheritance in OOP. As well as for the Abstract Factory design pattern.

Implementation: In R6, all classes are concrete and by default have an `initialize` method for construction. Therefore to make a class abstract we overload the `initialize` method as follows:
````R
> AbstractClass$set("public","initialize",function(){
+   stop(paste(getR6Class(self), "is an abstract class that can't be initialized."))
+ })

# So on construction
> AbstractClass$new()
````
````
Error in .subset2(public_bind_env, "initialize")(...) : 
  AbstractClass is an abstract class that can't be initialized.
````
where `getR6Class` is one of our helper functions that gets the classname of a given R6 object.