As there are no consistent naming conventions in R we use the following:

1. UpperCamelCase for class names
1. lowerCamelCase for methods and variables
1. .lowerCamelCase prefixed with a period for private variables or methods
1. lowercase_separated_by_underscores for constants
1. .lowercase_separated_by_underscores, prefixed with period, for private constants

Implemented distributions are sub-classes of their respective distribution-type. See the Distributions project for a full list.

## Classes
* Distribution
  * UnivariateDistribution
    * UnivarContinuousDistribution
      * TruncatedUnivarContinuousDistribution
    * UnivarDiscreteDistribution
      * TruncatedUnivarDiscreteDistribution
    * UnivarLebDecDistribution (?)
  * MultivariateDistribution 
    * MultivarContinuousDistribution 
      * TruncatedMultivarContinuousDistribution
    * MultivarDiscreteDistribution
      * TruncatedMultivarDiscreteDistribution
    * MultivarLebDecDistribution 
  * MatrixvariateDistribution 
    * MatrixvarContinuousDistribution 
      * TruncatedMatrixvarContinuousDistribution
    * MatrixvarDiscreteDistribution
      * TruncatedMatrixvarDiscreteDistribution
    * MatrixvarLebDecDistribution 
  * ConditionalDistribution 
    * CondContinuousDistribution 
    * CondDiscreteDistribution 
    * CondLebDecDistribution 
  * MixtureDistribution
    * HuberizedDistribution

## R6 Variables

### Private Variables
* .paramSet – The data-frame of parameters
* .traits (includes rspace, symmetry, image, support, gaps, lattice)
* .properties – Properties of distribution
* .fisherInfo – Required/useful fisher information of distribution
* .l2Deriv – Required/useful information about L2 Derviative of distribution
* .name – Long name of distribution (e.g. Binomial Distribution)
* .short_name – Short name for distribution and print methods, ideally same as base stats (e.g. binom)

## R6 Methods

### Public Methods

#### Getters and Setters
* getParams() – Gets parameter set
* getParamByName(name) – Gets row of parameter set for given parameter
* getParamValueByName(name) – Gets value of given parameter
* setParamByName(name, value) – Sets value of given parameter
* getTraits() – Gets all distribution traits
* getProperties() – Gets all distribution properties
* getRspace() – Gets rSpace from traits
* getSymmetry() – Gets symmetry from traits
* getImage() – Gets image from traits
* getSupport() – Gets support from traits
* getGaps() – Gets gaps from traits
* getLattice() – Gets lattice from traits

#### Distribution Methods
* pdf(x, log) – Evalutes probability density/mass function at x. Log pdf if log = TRUE.
* cdf(x, lower.tail, log) – Evaluates cumulative density function at x. If lower.tail = FALSE then this is survival function. Log cdf if log = TRUE. 
* survival(x) = cdf(x, lower.tail = FALSE, log = FALSE). 
* quantile(x, lower.tail, log) – Evaluates inverse cdf at x.
* rand(n) – Generates n samples from distribution. 
* hazard(x) = pdf(x)/survival(x). 
* cumHazard(x) = -log(survival(x)) = -cdf(lower.tail = FALSE, log = TRUE).
* mgf(x) – Evaluates moment generating function
* cf(x) – Evaluates characteristic function of distribution
* pgf(x) – Evaluates probability generating function of distribution
* fisher() – Evaluates fisher info of distribution
* m1df(upper) – Computes first moments clipped at upper
* m2df(upper) – Computes second moments clipped at upper

#### Distribution editing(?) methods 
* truncate(lower, upper) – Truncates support between limits. Returns wrapped distribution with property ‘truncated’ so to avoid statistics that cannot be computed (mean, mode, var, std, entropy)
* huberize(lower, upper) – Huberizes support between limits. Returns wrapped distribution with property ‘huberized’ so to avoid statistics that cannot be computed (mean, mode, var, std, entropy)(?)
* decompose() – Decomposes distribution into positive and negative parts

#### Statistical Methods 
* 'Operators' – Adding, convolution etc of RVs/distributions
* max() – Gets maximum of support
* min() – Gets minimum of support
* mean() – Computes the expectation
* var()  – Computes the variance
* cov(MultivariateDistribution) – Computes covariance matrix
* cor(MultivariateDistribution) – Computes correlation matrix
* iqr()  – Computes the inter-quartile range
* median()  – Computes the median
* mad()  – Computes the median absolute deviation
* sd()  – Computes the standard deviation
* skewness()  – Computes the skewness
* kurtosis(excess=TRUE)  – Computes the (excess) kurtosis
* isPlatykurtic() - Is excess kurtosis < 0 
* isMesokurtic() - Is excess kurtosis == 0 
* isLeptokurtic() - Is excess kurtosis > 0 
* modes() – Gets all modes if applicable
* mode() – Gets first mode
* scale() – Centres and scales distribution to expectation 0 and variance 1
* entropy(base=2) – Computes entropy of distribution with given base
* loglikelihood(matrix)	
* integrate(lower,upper) - Not straightforward exactly how to implement this and what signature it should take

#### Distance Measures 
* cvmDist(Distribution, Distribution) – Computes the Cramer-von Mises distance between two distributions (dispatch method depends on if distributions are AbsCont or Discrete)
* hellingerDist(Distribution, Distribution) – Computes the Hellinger distance between two distributions (dispatch method depends on if distributions are AbsCont or Discrete)
* kolmogorovDist(Distribution, Distribution) – Kolmogorov-Smirnov test for two distributions (dispatch method depends on if distributions are AbsCont or Discrete)
* totalvarDist(Distribution, Distribution) – Computes total variation distance between two distributions (dispatch method depends on if distributions are AbsCont or Discrete)
* kullbackleiblerDist(Distribution, Distribution) – Computes Kullback-Leibler divergence between two distributions (dispatch method depends on if distributions are AbsCont or Discrete)

#### Miscellaneous Methods 
* plot(type) – Plots distribution
* qqplot(type) – QQ-plot of distribution
* new() – Initizalize method for distribution, will depend on the distribution but arguments should only be values for distribution parameters
* print() – Print method for distribution
* strPrint() – Creates a string that is passed into print. Required for View methods and passing into data-frame type objects
* liesInSupport(x) – Tests if x lies in support of distribution object
* mixtureModel(distributions,…,priors) – Creates a mixture model from given distributions and prior probabilities (uniform if priors not given). Mixture models additionally have getters for the distributions and priors.
* conditionalModel(distribution) – Creates a conditional model from given distributions
* estimate(distribution, method, parameter) – Inference for given parameter via given method


### Private Methods
* .rToDpq() – Generates DPQ methods from R
* .rToDpqD() – Generates DPQ methods from R for discrete distributions
* .rToDpqLc() – Generates DPQ methods from R for Lebesgue decomposed distributions
* .d2p() – Generates density method from distribution
* .p2q() – Generates distribution method from quantile
* .p2d() – Generates distribution method from density
* .q2p() – Generates quantile method from distribution
* .setParams(list) – Sets parameter set, used only when initializing.

## Helper Functions
* assertDistrList(list) – Asserts if list contains only distributions (see checkmate)
* checkDistrList(list) – Checks if list contains only distributions (see checkmate)
* testDistrList(list) – Tests if list contains only distributions (see checkmate)
* assertPosDefSymmMatrix (matrix) – Asserts if a matrix is positive definitive and symmetrical
* listDistributions() – Lists all implemented distr6 distributions