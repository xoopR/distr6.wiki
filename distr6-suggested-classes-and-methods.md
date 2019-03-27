## Classes
* Distribution <br>
  * Univariate Distribution <br>
    * UniVarAbsContDistribution <br>
      * Arcsine <br>
      * Beta (beta) <br>
      * BetaPrime <br>
      * NonCentralBeta <br>
      * Cauchy (cauchy) <br>
      * Chi <br>
      * Chisquare (chisq) <br>
      * NonCentralChiSq <br>
      * DExp <br>
      * Logistic <br>
      * Uniform (unif) <br>
      * Student’s t (t) <br>
      * NonCentralTDist <br>
      * Weibull (Weibull) <br>
      * F Distribution (f) <br>
      * NonCentralFDist <br>
      * Normal (norm) <br>
      * InverseNormal <br>
      * Log-Normal (lnorm) <br>
      * Rayleigh <br>
      * Gamma (gamma) <br>
      * InverseGamma <br>
      * Exponential (exp) <br>
      * Cosine <br>
      * GeneralizedPareto <br>
      * Pareto <br>
      * EVD – Generalized extreme value distribution <br>
      * Erlang <br>
      * Frechet <br>
      * Triangular <br>
      * Laplace <br>
      * Levy <br>
      * VonMises <br>
    * UniVarDiscreteDistribution <br>
      * Bernoulli <br>
      * BetaBinomial <br>
      * Binomial (binom) <br>
      * Categorical <br>
      * DiscreteUniform <br>
      * Dirac <br>
      * Poisson (pois) <br>
      * PoissonBinomial <br>
      * Hypergeometric (hyper) <br>
      * Negative Binomial (nbinom) <br>
      * Geometric (geom) <br>
    * UnivarMixingDistribution <br>
    * UniVarLebDecDistribution (?) <br>
  * MultivariateDistribution <br>
    * MultiVarAbsContDistribution <br>
      * AbstractMvNormal <br>
      * MvNormal <br>
      * MvLogNormal <br>
      * Dirichlet <br>
    * MultiVarDiscreteDistribution <br>
      * Multinomial (multinom) <br>
    * MultiVarMixingDistribution <br>
    * MultiVarLebDecDistribution <br>
  * MatrixvariateDistribution <br>
    * MatrixVarAbsContDistribution <br>
      * Wishart <br>
      * InverseWishart <br>
    * MatrixVarDiscreteDistribution <br>
    * MatrixVarMixingDistribution <br>
    * MatrixVarLebDecDistribution <br>
  * ConditionalDistribution <br>
    * CondAbsContDistribution <br>
    * CondDiscreteDistribution <br>
    * CondMixingDistribution <br>
    * CondLebDecDistribution <br>
<br><br>

## R6 Variables and Methods <br><br>

### Public Methods <br>
* pdf(x) – Evalutes probability density/mass function at x. Should have an S3 dispatch ‘d’.<br>
* cdf(x) – Evaluates cumulative density function at x. Should have an S3 dispatch ‘p’.<br>
* quantile(x) – Evaluates inverse cdf at x. Should have an S3 dispatch ‘q’.<br>
* rand(n) – Generates n samples from distribution. Should have an S3 dispatch ‘r’. <br>
* survival(x) – Evaluates survival function at x.<br>
* hazard(x) – Evaluates hazard function at x<br>
* cumhazard(x) – Evaluates cumulative hazard at x<br>
* getParams() – Gets parameter set<br>
* getParamByName(name) – Gets row of parameter set for given parameter<br>
* getParamValueByName(name) – Gets value of given parameter<br>
* setParamByName(name, value) – Sets value of given parameter<br>
* getTraits() – Gets all distribution traits<br>
* getProperties() – Gets all distribution properties<br>
* getRspace() – Gets rSpace from traits<br>
* getSymmetry() – Gets symmetry from traits<br>
* getImage() – Gets image from traits<br>
* getSupport() – Gets support from traits<br>
* getGaps() – Gets gaps from traits<br>
* getLattice() – Gets lattice from traits<br>
* truncate(lower, upper) – Truncates support between limits. Returns wrapped distribution with property ‘truncated’ so to avoid statistics that cannot be computed (mean, mode, var, std, entropy)<br>
* plot(type) – Plots distribution<br>
* qqplot(type) – QQ-plot of distribution<br>
* new() – Initizalize method for distribution, will depend on the distribution but arguments should only be values for distribution parameters<br>
* decompose() – Decomposes distribution into positive and negative parts<br>
* print() – Print method for distribution<br>
* strprint() – Creates a string that is passed into print. Required for View methods and passing into data-frame type objects<br>
* liesInSupport(x) – Tests if x lies in support of distribution object<br><br><br>


### Private Variables<br>
* param.set – The data-frame of parameters<br>
* traits (includes rspace, symmetry, image, support, gaps, lattice)<br>
* properties – Properties of distribution<br>
* FisherInfo – Required/useful fisher information of distribution<br>
* L2Deriv – Required/useful information about L2 Derviative of distribution<br>
* name – Long name of distribution (e.g. Binomial Distribution)<br>
* short.name – Short name for distribution and print methods, ideally same as base stats (e.g. binom)<br><br>

### Private Methods<br>
* RtoDPQ() – Generates DPQ methods from R<br>
* RtoDPQ.d() – Generates DPQ methods from R for discrete distributions<br>
* RtoDPG.LC() – Generates DPQ methods from R for Lebesgue decomposed distributions<br>
* .D2P() – Generates density method from distribution<br>
* .P2Q() – Generates distribution method from quantile<br>
* .P2D() – Generates distribution method from density<br>
* .Q2P() – Generates quantile method from distribution<br>
* setParams(list) – Sets parameter set, used only when initializing.<br><br>

### S3 Dispatch Methods<br>
* Operators – Adding, convolution etc of RVs/distributions<br>
* max(Distribution) – Gets maximum of support<br>
* min(Distribution) – Gets minimum of support<br>
* mean(Distribution) – Computes the expectation<br>
* var(Distribution)  – Computes the variance<br>
* cov(MultivariateDistribution) – Computes covariance matrix<br>
* cor(MultivariateDistribution) – Computes correlation matrix<br>
* IQR(Distribution)  – Computes the inter-quartile range<br>
* median(Distribution)  – Computes the median<br>
* mad(Distribution)  – Computes the median absolute deviation<br>
* sd(Distribution)  – Computes the standard deviation<br>
* skewness(Distribution)  – Computes the skewness<br>
* kurtosis(Distribution)  – Computes the kurtosis<br>
* modes(Distribution) – Gets all modes if applicable<br>
* mode(Distribution) – Gets first mode<br>
* scale(Distribution) – Centres and scales distribution to expectation 0 and variance 1<br>
* entropy(Distribution, base=2) – Computes entropy of distribution with given base<br>
* mgf(Distribution) – Evaluates moment generating function<br>
* cf(Distribution) – Evaluates characteristic function of distribution<br>
* pgf(Distribution) – Evaluates probability generating function of distribution<br>
* Fisher(Distribution) – Evaluates fisher info of distribution<br>
* m1df(Distribution, upper) – Computes first moments clipped at upper<br>
* m2df(Distribution, upper) – Computes second moments clipped at upper<br>
* CvMDist(Distribution, Distribution) – Computes the Cramer-von Mises distance between two distributions (dispatch method depends on if distributions are AbsCont or Discrete)<br>
* HellingerDist(Distribution, Distribution) – Computes the Hellinger distance between two distributions (dispatch method depends on if distributions are AbsCont or Discrete)<br>
* KolmogorovDist(Distribution, Distribution) – Kolmogorov-Smirnov test for two distributions (dispatch method depends on if distributions are AbsCont or Discrete)<br>
* TotalVarDist(Distribution, Distribution) – Computes total variation distance between two distributions (dispatch method depends on if distributions are AbsCont or Discrete)<br>
* KullbackLeiblerDist(Distribution, Distribution) – Computes Kullback-Leibler divergence between two distributions (dispatch method depends on if distributions are AbsCont or Discrete)<br>
* Estimate(distribution, method, parameter) – Inference for given parameter via given method<br>
* MixtureModel(distribution,…,priors) – Creates a mixture model from given distributions and prior probabilities (uniform if priors not given). Mixture models additionally have getters for the distributions and priors.<br><br><br>

### Helper Functions<br>
* assertDistrList(list) – Asserts if list contains only distributions (see checkmate)<br>
* checkDistrList(list) – Checks if list contains only distributions (see checkmate)<br>
* testDistrList(list) – Tests if list contains only distributions (see checkmate)<br>
* assertPosDefSymmMatrix (matrix) – Asserts if a matrix is positive definitive and symmetrical<br>
* listDistributions() – Lists all implemented distr6 distributions<br>