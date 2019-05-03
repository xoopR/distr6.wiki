There are currently no standard best practices for documentation in R6 and it is not supported directly by roxygen documentation. This page will document the practices that we use for consistency, but we welcome feedback and discussion about whether these are the 'best' practices for R6 documentation.

We use a reduced version of the Sets R6 object for example. Each class definition is written in a separate R script with the filenames in the form "ParentClassName_ClassName.R".

Edit: After consideration and exploration of common documentation pages (in particular dnorm) I have edited this style so that it uses more standard fields @param, @return, etc. at the loss of inheriting sections. I believe a more familiar and shorter page with links to parent classes, is easier to follow than listing all inherited methods.

Edit 2: Getting documentation to pass Travis checks is virtually impossible with R6. Hence we have to rely on a custom 'usage' section.

***

### Documenting Class Generators

For R6 class generators, docstrings are written for a NULL object with the `@name` field given as the name of the class generator to document, in this case "SetInterval". Each public method has its own `@return`, `@name` and `@usage` but all share the same `@rdname` which references the class. We use `@param` to specify arguments to the constructor and to public methods (they are specified at the beginning and not for each method individually to avoid overlap).

````R
#' @title R6 Generalised Class for Symbolic Sets and Intervals
#'
#' @description The parent class to sets and intervals in R6.
#' @name SetInterval
#'
#' @section Usage: SetInterval$new(symbol, type, lower, upper, dimension)
#' @return \code{SetInterval$new} constructs an R6 object of class SetInterval.
#'
#' @param symbol string representation of set/interval.
#' @param type string for interval type, one of (), (], [), []
#' @param lower numeric lower limit of set/interval
#' @param upper numeric upper limit of set/interval
#' @param dimension numeric dimension of set/interval
#'
#' @details Whilst this is not an abstract class, direct construction is generally not advised.
#'   Construction should instead be called on 'Set' or 'Interval'
#'
#' @seealso \code{\link{Set}} for R6 set objects and \code{\link{Interval}} for R6 interval objects.

#' @export
NULL


#' @export
SetInterval <- R6::R6Class("SetInterval")
SetInterval$set("public","initialize",function(symbol, type, lower, upper, dimension){})

#' @rdname SetInterval
#' @name lower
#' @section Usage: $lower()
#' @return \code{lower} gets lower limit of set/interval
SetInterval$set("public","lower",function(){})
````

***

### Documenting Inheritance

We do not directly inherit methods in documentation but instead link to the parent class, e.g.:

````R
#' @title Symbolic Interval Object
#'
.......
#'
#' @seealso The parent class \code{\link{SetInterval}} for a full list of inherited methods and variables.
NULL
````

***

### Documenting Many Leaves
Finally, to document multiple classes that all inherit from the same parent class and share a similar structure, we do this using the `@rdname` tag. For example for two special type mathematical sets, inheriting from `SpecialSet`
````R
#' @rdname SpecialSet
#' @section Usage: naturals$new(dim = 1)
naturals <- R6::R6Class("naturals",inherit = SpecialSet)
naturals$set("public", "initialize", function(dim = 1){})

#' @rdname SpecialSet
#' @section Usage: posNaturals$new(dim = 1)
posNaturals <- R6::R6Class("posNaturals",inherit = SpecialSet)
posNaturals$set("public", "initialize", function(dim = 1){})
````