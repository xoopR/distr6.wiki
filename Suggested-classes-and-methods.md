As there are no consistent naming conventions in R we use the following:

1. UpperCamelCase for class names
1. lowerCamelCase for methods and variables
1. .lowerCamelCase prefixed with a period for private variables or methods
1. lowercase_separated_by_underscores for constants
1. .lowercase_separated_by_underscores, prefixed with period, for private constants

Abstract objects are in _italics_. <br>
Decorators are followed by (D.).

## R6 Classes
* _Distribution_
* _UnivariateDistribution_
* _MultivariateDistribution_
* _MatrixvariateDistribution_
* _DiscreteDistribution_
* _ContinuousDistribution_
* _MixtureDistribution_
* _LebDecDistribution_
* _XVariateTypeDistribution_
* _Decorators_ (D.)
* Survival (D.)
* Measures (D.)
* CoreStatistics (D.)
* ExoticStatistics (D.)
* ProbFamily
* XProbFamily
* ConcreteXVariateTypeDistribution
* ConditionalDistribution
* JointDistribution
* SpecificXvTDistribution
* _GenericWrapper_
* TransformationWrapper
* TransformationAWrapper
* TransformationBWrapper
* TruncatedDistributionWrapper
* HuberizedDistributionWrapper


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
* getTraits(_trait_): function
* getProperties(_property_): function
* getParameters(_id, name_): function - If no arguments given, returns data.table otherwise row
* getParamValue(_id, name_): function
* setParamValueById(_id, name_): function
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

### MultivariateDistribution
* cov(): function
* cor(): function

### XvarTDistribution
* pdf(x, log=FALSE): function
* cdf(x, log=FALSE, lower.tail=FALSE): function
* quantile(x, log=FALSE, lower.tail=FALSE): function
* expectation(): function
* var(): function
* median(): function
* mode(which=1): function - which modes to return, anything other than integer returns all where applicable
* new(...): function

### SurvivalDecorator
* survival(x,log=FALSE): function
* hazard(x,log=FALSE): function
* cumHazard(x,log=FALSE): function
* survival2Norm(x,lower,upper): function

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
* getSkewness(): function - either negative skew, positive skew, symmetric
* isSymmetric(): function - getSkewness()=="symmetric"
* isNegativeSkew(): function - getSkewness()=="negative skew"
* isPositiveSkew(): function - getSkewness()=="positive skew"
* kurtosis(excess=TRUE): function - returns numeric
* getKurtosis(): function - either platykurtic, mesokurtic, leptokurtic
* isPlatykurtic(): function - getKurtosis()=="platykurtic"
* isMesokurtic(): function - getKurtosis()=="mesokurtic"
* isLeptokurtic(): function  - getKurtosis()=="leptokurtic"
* kthMoment(k): function

### MeasuresDecorator
* cvmDist(distr): function - Cramer von Mises
* hellingerDist(distr): function
* kolmogorovDist(distr): function 
* totalVarDist(distr): function
* kullbackLeiblerDist(distr): function

### ExoticStatisticsDecorator
* cdfAntiDeriv(x,lower,upper): function
* cdf2Norm(x,lower,upper): function
* pdf2Norm(x,lower,upper): function
* logCdf(x): function - better accuracy than cdf(log=T)
* generalisedIntegral(): function

### GenerationWrapper
* rToDpq()
* d2p()
* p2q()
* p2d()
* q2p()

### ProbFamily
* L2Deriv: dictionary
* FisherInfo: dictionary

### Traits - Dictionary containing:
* valueSupport: character - Continuous/Discrete
* variateForm: character - Uni/Multi/Matrixvariate
* Type: set - If given then the two above are calculated automatically

### Properties - Dictionary containing:
* kurtosis: character - getKurtosis()
* skewness: character - getSkewness()
* support: set
* distrDomain: set

### .privateProperties - Dictionary containing:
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
* ConditionalDistr(distr, distr,...)
* JointDistr(distr, distr,...)
* TransformationA(distr,...)
* truncate(distr, lower, upper)
* huberize(distr, lower, upper)
* decompose(distr, lower, upper)

### Dispatch Methods & Other Functions
* mean(distr) - distr$expectation()
* operators - +,-,*,[,[<-,...
* assert/check/testDomain(distr, x)
* assert/check/testSupport(distr, x)
* assert/check/testType(distr, x)
* assert/check/testDistrList(distr, x)
* listDistributions(_properties_, _traits_)
