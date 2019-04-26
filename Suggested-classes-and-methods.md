As there are no consistent naming conventions in R we use the following:

1. UpperCamelCase for class names
1. lowerCamelCase for methods and variables
1. .lowerCamelCase prefixed with a period for private variables or methods
1. lowercase_separated_by_underscores for constants
1. .lowercase_separated_by_underscores, prefixed with period, for private constants

Abstract objects are in _italics_. <br>
Decorators are followed by (D.).

## R6 Classes
* _DistributionFamily_
* _Distribution_
* _Decorator_ (D.)
* CoreStatistics (D.)
* ExoticStatistics (D.)
* _ProbFamily_
* ConcreteProbFamily
* ConcreteDistribution
* ConditionalDistribution
* MixtureDistribution
* _GenericDistributionWrapper_
* _TransformationWrapper_
* ConcreteTransformationWrapper
* TruncatedDistributionWrapper
* HuberizedDistributionWrapper
* GenerationWrapper

## R6 Variables and Methods
Optional paramaters are in _italics_. <br>
Default values for parameters given after equality sign. <br>
Below are R6 methods/variables, S3 auto-generated via R62S3.

### Distribution
* traits: dictionary - See below for more details
* properties: dictionary - See below for more details
* name: character
* short_name: character
* description: character
* .parameters: data.table - See below for more details
* .privateproperties: dictionary - See below for more details
* traits(_trait_): function - traits accessor
* valueSupport(): function - valueSupport accessor
* variateForm(): function - variateForm accessor
* type(): function - type accessor
* symmetry(): function - accessor
* support(): function - accessor
* distrDomain(): function - accessor
* getProperties(_property_): function
* getParameters(_id, name_): function - If no arguments given, returns data.table otherwise row
* getParamValue(_id, name_): function - `getParameters(...)[["value"]]`
* setParamValue(_id, name_): function
* print(): function
* arithmetics(): functions - including convolution
* rand(n): function
* liesInSupport(x): function
* max(): function - of support
* min(): function - of support
* summary(full = TRUE): function
* sd(): function - generalised to `sqrt(var())`
* plot(...): function
* qqplot(...): function
* .makeParameters(list): function - used only in construction
* .strprint: character

### ConcreteDistribution
* pdf(x, log=FALSE): function
* cdf(x, log=FALSE, lower.tail=FALSE): function
* quantile(x, log=FALSE, lower.tail=FALSE): function
* expectation(): function
* var(): function
* cov(): function - var() if univariate
* cor(): function - NULL if univariate
* median(): function
* mode(which=1): function - which modes to return, anything other than integer returns all where applicable
* new(...): function

### CoreStatisticsDecorator
* mgf(x): function
* cf(x): function
* pgf(x): function
* mad(): function
* iqr(): function
* fisher(): function
* entropy(base=2): function
* scale(): function
* skewness(): function - returns numeric
* skewnessType(): function - either negative skew, positive skew, no skew
* kurtosis(excess=TRUE): function - returns numeric
* kurtosisType(): function - either platykurtic, mesokurtic, leptokurtic
* kthMoment(k): function

### ExoticStatisticsDecorator
* cdfAntiDeriv(x,lower,upper): function
* cdf2Norm(x,lower,upper): function
* pdf2Norm(x,lower,upper): function
* logCdf(x): function - better accuracy than cdf(log=T)
* generalisedIntegral(): function
* survival(x,log=FALSE): function
* hazard(x,log=FALSE): function
* cumHazard(x,log=FALSE): function
* survival2Norm(x,lower,upper): function

### GenerationWrapper
* rToDpq()
* d2p()
* p2q()
* p2d()
* q2p()

### ProbFamily
* L2Deriv: list
* FisherInfo: list

### Traits - Dictionary containing:
* valueSupport: character - Continuous/Discrete
* variateForm: character - Uni/Multi/Matrixvariate
* Type: setS3 - If given then the two above are calculated automatically

### Properties - list containing:
* kurtosis: character - getKurtosis()
* skewness: character - getSkewness()
* support: setS3
* distrDomain: setS3

### .privateProperties - list containing:
* lattice: list

### Parameters - Data-table containing:
* id: character
* name: character
* value: numeric
* default: numeric
* settable: logical - or 'fixed'
* fittable: logical
* class: character - numeric/integer, or 'valueSupport'
* range: vector numeric - or 'lower'/'upper'
* description: character

## S3 Constructors, Methods & Other Functions

### Constructors
* BinomialDistribution(...) (etc.)
* Distribution(...)
* ConditionalDistribution(distr, distr,...)
* JointDistribution(distr, distr,...)
* MixtureDistribution(distr, distr,...)
* TransformationA(distr,...)
* truncate(distr, lower, upper)
* huberize(distr, lower, upper)
* decompose(distr, lower, upper)

### Measures
* cvmDist(distr, distr): function - Cramer von Mises
* hellingerDist(distr, distr): function
* kolmogorovDist(distr, distr): function 
* totalVarDist(distr, distr): function
* kullbackLeiblerDist(distr, distr): function

### Dispatch Methods & Other Functions
* mean(distr) - distr$expectation()
* operators - +,-,*,[,[<-,...
* listDistributions(_properties_, _traits_)
* is/assert/check/testDomain(distr, x)
* is/assert/check/testSupport(distr, x)
* is/assert/check/testType(distr, x)
* is/assert/check/testDistrList(distr, x)
* is/assert/check/testSymmetric(distribution)
* is/assert/check/testNegativeSkew(distribution)
* is/assert/check/testPositiveSkew(distribution)
* is/assert/check/testNoSkew(distribution)
* is/assert/check/testPlatykurtic(distribution)
* is/assert/check/testMesokurtic(distribution)
* is/assert/check/testLeptokurtic(distribution)