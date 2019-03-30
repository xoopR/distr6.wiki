# User Interaction Sketches/Use-Cases

***

These sketches can be split into two three categories:
1. Less technical users who would use distr6 as a (hopefully) cleaner and more efficient alternative to the functions in base stats. Some may have a background in OOP and therefore prefer to use R6 method calls whereas others may opt for dispatch.
1. Users who are coming to R with a knowledge of Statistics and want to use distr6 for statistical analysis or inference.
1. distr6 as an interface/return object from modelling packages such as a probabilistic modelling interface in R

For each of these we will use R6 notation for OOP method calls and S3 notation for dispatch, for example to calculate the mean from a Binomial distribution:
````R
B <- Binomial(size = 10, prob = 0.5)
B$mean() # R6 method call
mean(B) # S3 dispatch
````
***
#### Use Case: Finding distributions by property and/or trait
***
**Brief:** A user, possibly unsure about which distribution to interact with, can list all distributions by properties or traits

**Basic flow:**
  1. Call to listDistributions(), properties or traits can be specified
  2. System returns a data-frame of all distributions satisfying the requirements (all if none specified)

***
#### Use Case: For statistical analysis
***
**Brief:** Constructing a distribution in distr6 is equivalent to defining a random variable following that distribution. Then one can evaluate that random variable's density, distribution, quantile or other statistical features.

**Basic flow:**
  1. Construct a given distribution
  2. Use method calls or dispatch to call the relevant statistical function

**Pseudo-code:**
````R
B <- Binomial(size = 10, prob = 0.2)
B$mean() # mean(B)
B$var() # var(B)
B$pdf(2) # pdf(B, 2)
B$cdf(2) # cdf(B, 2)
B$quantile(0.4) # quantile(B, 0.4)
````

***
#### Use Case: Simulation
***
**Brief:** Simulating numbers from a given distribution.

**Basic flow:**
  1. Construct a given distribution
  2. Via R6 or S3 simulate x numbers from the distribution

**Pseudo-code:**
````R
B <- Binomial(size = 10, prob = 0.2)
B$rand(100) # rand(100)
````

***
#### Use Case: Plotting distributions
***
**Brief:** Plotting specified functions from a given distribution.

**Basic flow:**
  1. Construct a given distribution
  2. Call plot() on the distribution, either specifying function or cycling through all, and either specifying range or over (reasonable) support

**Pseudo-code:**
````R
N <- Normal(mean = 0, sd = 1)
plot(N, rep="hazard",range=c(-1,1), type="l") # Plots a line plot of hazard function over (-1,1)
plot(N, plots = 2) # Plots line plots (suggested default for AbsContDist) for the first two possible representations (e.g. pdf and cdf) then 'Press ENTER to continue' to see more plots 
````

***
#### Use Case: Estimating model parameters
***
**Brief:** Given a constructed distribution and a data-frame type object of empirical data, perform statistical inference for a given method to estimate the specified parameter.

**Basic flow:**
  1. Construct a distribution
  1. Create or load a dataset of empirical data
  1. Call `Estimate()` with distribution, data and specified method as arguments

**Pseudo-code:**
````R
N <- Normal(sd=1)
x <- load(data.dat)
Estimate(method = "mle", distr = N, param = "mean", data = x)
````

***
#### Use Case: Conditioning
***
**Brief:**

**Basic flow:**
  1. 
  2. 

***
#### Use Case: Mixing Distributions
***
**Brief:**

**Basic flow:**
  1. 
  2. 

***
#### Use Case: Describing data (xdataframe)
***
**Brief:**

**Basic flow:**
  1. 
  2. 

***
#### Use Case: Probabilistic Modelling
***
**Brief:**

**Basic flow:**
  1. 
  2. 