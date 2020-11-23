`setwd("C:/Users/tusht/Downloads/GL/")`

`myd = read.csv("CardioGoodFitness.csv")`

`summary(myd)`

`attach(myd)`

`# Product wise sumary `

`by(myd, INDICES = Product, FUN=summary)`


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

###  Read file 
     library(Rserve)

     sales = read.csv(file.choose())

     names(sales)

     dim(sales)

     summary(sales) 

     attach(sales)

     plot(x,y)

### Plots 
    plot(sales$Parking,sales$sale)

    summary(sales$Parking)

     hist(sales$sales)



