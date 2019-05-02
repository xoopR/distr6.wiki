There are currently no standard best practices for documentation in R6 and it is not supported directly by roxygen documentation. This page will document the practices that we use for consistency, but we welcome feedback and discussion about whether these are the 'best' practices for R6 documentation.

We use a reduced version of the Sets R6 object for example. Each class definition is written in a separate R script with the filenames in the form "ParentClassName_ClassName.R".

***

### Documenting Class Generators

For R6 class generators, docstrings are written for a NULL object with the `@name` field given as the name of the class generator to document, in this case "SetInterval". Specifying `@return` avoids errors in not specifying `@value`. We use `@param` to specify arguments to the constructor.

````R
#' @title R6 Generalised Class for Symbolic Sets and Intervals
#'
#' @description The parent class to sets and intervals in R6.
#' @return An R6 object of class SetInterval.
#' @name SetInterval
#'
#' @usage \code{SetInterval$new(symbol, type, lower, upper, dimension)}
#'
#' @param \code{symbol} string representation of set/interval.
#' @param \code{type} string for interval type, one of (), (], [), []
#' @param \code{lower} numeric lower limit of set/interval
#' @param \code{upper} numeric upper limit of set/interval
#' @param \code{dimension} numeric dimension of set/interval
#'
#' @section Methods:
#'
#' \code{$lower()} Get lower limit of set/interval
#'
NULL


#' @export
SetInterval <- R6::R6Class("SetInterval")
SetInterval$set("public","initialize",function(symbol, type, lower, upper, dimension){})
SetInterval$set("public","lower",function(){})
````

***

### Documenting Inheritance

Inheritance is made easy with the tags `@InheritSection` and `@InheritParams`.

````R
#' @title Symbolic Set Object
#'
#' @description An R6 set object for symbolic representation of mathematical sets.
#' @return An R6 object of class set.
#' @name set
#'
#' @usage \code{Set$new(...)}
#'
#' @param \code{...} objects of any type to pass as set elements.
#'
#' @inheritSection SetInterval Methods
#'
#' @details All arguments passed to the constructor are elements in the set. See
#'   \code{\link{SetInterval}} for inherited methods and variables.
#'
#' @seealso The parent class \code{\link{SetInterval}}.
NULL

#' @export
Set <- R6::R6Class("Set", inherit = SetInterval)
Set$set("public","initialize",function(...){})
````

***

### Documenting Many Leaves
Finally, to document multiple classes that all inherit from the same parent class and share a similar structure, we do this using the `@rdname` tag. For example for two special type mathematical sets, inheriting from `SpecialSet`
````R
#' @rdname SpecialSet
#' @usage naturals$new(dim = 1)
naturals <- R6::R6Class("naturals",inherit = SpecialSet)
naturals$set("public", "initialize", function(dim = 1){
  super$initialize(dim, lower = 0, type = "[)")
})

#' @rdname SpecialSet
#' @usage posNaturals$new(dim = 1)
posNaturals <- R6::R6Class("posNaturals",inherit = SpecialSet)
posNaturals$set("public", "initialize", function(dim = 1){
  super$initialize(dim, lower = 1e-09, type = "[)")
})
````