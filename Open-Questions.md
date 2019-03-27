* Are the following functions in distr useful/required?
  * m1df(upper) - First moments clipped to ‘upper’ parameter
  * m2df(upper) - Second moments clipped to ‘upper’ parameter
  * isKerAinKerB – Checks if null space of A is a subspace of null space of B
  * EuclideanNorm – Columnwise evaluated Euclidean norm
  * QuadFormNorm – Columnwise evaluated norm
  * gaps(AbsContDistribution) - Returns where there are gaps in the support of a AbsCont distribution
  * Asymmetric Total Variation Distance - Can’t find any references beyond their own work
  * checL2Deriv(Distribution) - Returns precisions and centering of Fisher Info and max deviation
* Is information about L2Derive useful/required?
* How much information about Fisher Info is useful/required?
* How best to separate ‘properties’ and ’traits’ and should they indeed be separated?
* Should the following be wrappers, inherited classes or composite classes:
  * Conditional Distributions
  * Lebesgue Decomposed Distributions
  * Truncated Distributions (I suspect this should be a separate class as some statistical functions are dependent on it, e.g. mean)