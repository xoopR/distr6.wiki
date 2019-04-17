# Conclusions from Design Issues

## Method/Variable Naming

**Issue:** How to name methods and variables

**Conclusion:** Use informative names for R6 variables/methods. Copy these for S3. Avoid masking where possible but make use of S3 generics to help user-experience. e.g. To find the expectation of a distribution D: `D$expectation()`, `expectation(D)`, `mean(D)`. This will be re-visited once the final list of methods and variables is drawn up.

## Traceability

**Issue:** How best to trace the automatic generation of functions so that the user can understand at any point how an automatically generated function was derived.

**Conclusion:** This is important to a technical user but less so to a non-technical user. This is solved in two ways: first in a generic wrapper that allows a call to original distributions and secondly by using dynamic commenting within functions that outlines the most important features of the new function. Where and when we use these comments will be re-visited in implementation.

## Debugging

**Issue:** How to make use of input validation and internal checks.

**Conclusion:** Use 'checkmate' style functions with three options for validation: check, assert and test. These either throw errors that stop the code or return error strings that don't stop the code. All three are implemented and the user can select which to use. By default we use check so that in long argument chains the code isn't broken but informative errors are produced.

## Plottable Structure

**Issue:** Enable a plot method that returns a list structure that can be passed to ggplot or plot

**Conclusion:** Essential data to keep are a range of inputs to the distribution, outputs depending on function to plot, model quantiles (where appropriate) and separately a list of graphical parameters that can be utilised by ggplot or plot but can also be overwritten by user

## Exotic Functions

**Issue:** How to separate 'core' functions from 'exotic' functions, i.e. functions that a non-technical user may desire vs. more complex functions

**Conclusion:** Use the Decorator design pattern to separate different types of exotic functions, e.g. Measures, Survival, Statistical Theory. But have all available through S3 dispatch. Need to confirm this is possible in R6 (that we can have dynamic initialization).

## Global vs Local Options

**Issue:** Should options for functions and auto-generation be set via global options or locally (as parameters).

**Conclusion:** Wherever possible all options should be set locally. In the case of overloading arithmetics e.g. '+' or where we want to simplify the number of arguments, we set defaults in the R6 method, which is then called by the overloaded arithmetic or dispatch.

## Domain Specification

**Issue:** How should the domain/scientific type of the variable be identified?

**Conclusion:** Make a S3 Object called 'Set' where mathematical sets can be defined and easily parsed. Use this to have a 'ScientficType' as a trait and a 'distrDomain' and 'support' as properties. These include 'gaps'.

## Type Hierarchy

**Issue:**

**Conclusion:** 

## Lists/Dictionaries/Classes

**Issue:**

**Conclusion:** 

## Abstraction of distr and probfam

**Issue:**

**Conclusion:** 

## Automated generation of p/d/q/r

**Issue:**

**Conclusion:** 

## Summary method

**Issue:**

**Conclusion:** 

## distr functions to carry forward

**Issue:**

**Conclusion:** 

## Estimate/fit method

**Issue:**

**Conclusion:** 

## L2Deriv and FisherInfo

**Issue:**

**Conclusion:** 

## Properties vs Traits

**Issue:**

**Conclusion:** 

## Implementation of joint, truncated/huberized distributions

**Issue:**

**Conclusion:** 
