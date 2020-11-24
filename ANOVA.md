## ANOVA 
Compares if difference between group means  are significant enough to classify them into different groups 

### FStatistic
     FStatistic = 

### Find variances are significant 

     aov(sales~Parking)

     summary(aov(sales~Parking))



### Fstatistic 
    critical value  = qf(.95,3,893) 
    probability of the FStatistic = 1-pf(3.129,3,893)    //Area Under the curve to the rightside of critical value


### Turkey Kramer test  - 
     
pf(     

