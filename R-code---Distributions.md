# Binomial Example 
Success = c(0,1,2,3,4,5,6,7)

probability = dbinom(Success,7,.6)

data.frame(Success,probability)

cumulative = pbinom(Success,size = 7,prob=.60)

data.frame(Success,probability,cumulative)

# Poisson example 

dpois(4,lambda=3)

ppois(3,lambda = 3,lower.tail = FALSE)


# NOrmal
mu=.295

sigma =0.025

pnorm(.28,mu,sigma)

pnorm(0.350,mu,sigma, lower.tail = FALSE)

# BEtween 2 value
pnorm(.340,mu,sigma) - pnorm(.26,mu,sigma,)
