As there are no consistent naming conventions in R we use the following:

1. UpperCamelCase for class names
1. lowerCamelCase for methods and variables
1. .lowerCamelCase prefixed with a period for private variables or methods
1. lowercase_separated_by_underscores for constants
1. .lowercase_separated_by_underscores, prefixed with period, for private constants

Abstract objects are in _italics_. <br>
Decorators are followed by (D.).
Classes/with methods in ~strikethrough~ are implemented, [see here](https://raphaels1.github.io/distr6/articles/api_lifecycle.html)

## R6 Classes
* _DistributionFamily_
* ~Distribution~
* ~_Decorator_ (D.)~
* ~CoreStatistics (D.)~
* ~ExoticStatistics (D.)~
* _ProbFamily_
* ConcreteProbFamily
* ConditionalDistribution
* ~MixtureDistribution~
* ~_GenericDistributionWrapper_~
* _TransformationWrapper_
* ConcreteTransformationWrapper
* ~TruncatedDistributionWrapper~
* ~HuberizedDistributionWrapper~
* ~FunctionImputationWrapper~
* ~ParameterSets~

## R6 Variables and Methods
Optional paramaters are in _italics_. <br>
Default values for parameters given after equality sign. <br>
Below are R6 methods/variables, S3 auto-generated via R62S3.

### Distribution
* ~traits: list~
* ~properties: lise~
* ~name: character~
* ~short_name: character~
* ~description: character~
* ~.parameters: ParameterSet~
* ~valueSupport(): function~ 
* ~variateForm(): function~ 
* ~type(): function~ 
* ~symmetry(): function~ 
* ~support(): function~ 
* ~distrDomain(): function~
* ~parameters(_id_): function~
* ~setParamValue(_id, name_): function~
* ~print(): function~
* arithmetics(): functions - including convolution
* ~liesInSupport(x): function~
* ~max(): function - of support~
* ~min(): function - of support~
* ~summary(full = TRUE): function~
* ~sd(): function - generalised to `sqrt(var())`~
* ~plot(...): function~
* ~qqplot(...): function~
* ~median(): function~
* ~pdf(x, log=FALSE): function~
* ~cdf(x, log=FALSE, lower.tail=FALSE): function~
* ~quantile(x, log=FALSE, lower.tail=FALSE): function~
* ~rand(n): function)~
* ~new(...): function~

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

## S3 Constructors, Methods & Other Functions

### Constructors
* ~Distribution(...)~
* ConditionalDistribution(distr, distr,...)
* ~JointDistribution(distr, distr,...)~
* ~MixtureDistribution(distr, distr,...)~
* TransformationA(distr,...)
* ~truncate(distr, lower, upper)~
* ~huberize(distr, lower, upper)~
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
* ~listDistributions(_properties_, _traits_)~
* ~listDecorators~
* ~listSpecialSets~
* ~assertions~