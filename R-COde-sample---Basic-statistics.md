setwd("C:/Users/tusht/Downloads/GL/")
myd = read.csv("CardioGoodFitness.csv")
summary(myd)
attach(myd)
# Product wise sumary 
by(myd, INDICES = Product, FUN=summary)

f = table(as.vector(Miles))
Mode =names(frequency)[f=max(f)]
Mode
sd(Miles)
hist(Miles,col="red")
library(lattice)
histogram(~Miles|Gender)
boxplot(Miles)

install.packages("rpivotTable")
library(rpivotTable)
rpivotTable(myd)