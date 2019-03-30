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

### distr6 for non-technical users

***

**Use Case: Finding distributions by property and/or trait**<br>
Brief: A user, possibly unsure about which distribution to interact with, can list all distributions by properties or traits<br>
Basic flow:
  1. Call to listDistributions(), properties or traits can be specified
  2. System returns a data-frame of all distributions satisfying the requirements (all if none specified)

**Use Case: For statistical analysis**<br>
Brief: Constructing a distribution in distr6 is equivalent to defining a random variable following that distribution. Then one can evaluate that random variable's density, distribution, quantile or other statistical features. <br>
Basic flow:
  1. Construct a given distribution
  2. Use method calls or dispatch to call the relevant statistical function <br>
Pseudo-code:
````R
B <- Binomial(size = 10, prob = 0.2)
B$mean() # mean(B)
B$var() # var(B)
B$pdf(2) # pdf(B, 2)
B$cdf(2) # cdf(B, 2)
B$quantile(0.4) # quantile(B, 0.4)
````

**Use Case: Estimating model parameters**<br>
Brief: <br>
Basic flow:
  1. 
  2. 

**Use Case: Creating conditional distributions**<br>
Brief: <br>
Basic flow:
  1. 
  2. 

**Use Case: Creating mixing distributions**<br>
Brief: <br>
Basic flow:
  1. 
  2. 

**Use Case: For describing data (xdataframe)**<br>
Brief: <br>
Basic flow:
  1. 
  2. 

**Use Case: For probabilistic modelling (pslr)**<br>
Brief: <br>
Basic flow:
  1. 
  2. 

### distr6 for statistical analysis

### distr6 for probabilistic modelling

1. Non-technical users using distr6 as an alternative 
1.
1.
1.
