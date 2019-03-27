The below is a rough timeline for the distr6 version 1 release. All dates are targets.

1. Design documentation
    1. 1st April: User-interaction sketches
    2. 1st April [x]: Draw up a list of high-priority distributions to implement based on:
        1. distr
        2. R's stats package
        3. Distributions.jl
        4. User-interaction sketches
   3. Mid April: Draw up list of methods to implement based on list above
   4. Mid April: Finalise design choices regarding R6 vs S3 and separating methods accordingly
   5. Mid April: Finalise design choices regarding minimalist OO approach and maximising abstract classes vs. fully OO approach and increasing inheritance and composite classes
   6. Mid April: Draw up final UML diagrams and documentation, publish to Wiki.
2. Mid May: Fully implement and test Binomial and Normal distributions
3. 1st July: Implement planned univariate, multivariate and matrixvariate distributions
4. 1st August: Add functionality for truncated distributions
5. 1st August: Add functionality for conditional distributions
6. 1st August: Add functionality for mixing distributions
7. August: Bug testing
8. August: Write up documentation for CRAN publication 
9. 1st September: Publish V1 to CRAN