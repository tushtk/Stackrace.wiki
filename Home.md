# Stackrace


## Programming/frameworks
1. COBOL
2. Python
3. R
4. C++
5. Java
6. Go
7. Django/flask/type script

## Database
1. Cassandra
2. DB2
3. Postgres
4. mySQL

## Concepts 

1. Linux OS 
2. Containerization
    [Docker](https://github.com/tushtk/Stackrace/wiki/Docker)
3. Network protocols/layers - 
4. DNS
5. Data warehousing concepts


## Analytics Reference

1. Gain Calculation - 
Gain = impurity in parent node - Average impurity child nodes

2. Jacard Similarity

The Jaccard Similarity, also called the Jaccard Index or Jaccard Similarity Coefficient, is a classic measure of similarity between two sets that was introduced by Paul Jaccard in 1901. Given two sets, A and B, the Jaccard Similarity is defined as the size of the intersection of set A and set B (i.e. the number of common elements) over the size of the union of set A and set B (i.e. the number of unique elements).

3. The Overlap Coefficient, also known as the Szymkiewicz–Simpson coefficient, is defined as the size of the union of set A and set B over the size of the smaller set between A and B.

## Statistics Reference
1. Selecting right test

Data type | EDA | 1 to standard | 1 to 1 | Multiple
----------| ----| ------------- | ------ | --------
Coninuous | Mean/Median/Mode | 1 Sample T test | 2 Sample T test | One way ANOVA
Coninuous          |                  | 1 Sample wilcoxin test  |Mann-whitney test | Kruskal wallis test
Discrete | Proportions |  | Chaid | 

2. Hypothesis tests >> 
 
Test | Purpose | Notes
-----|---------| ---------------
Levene's test | Test homoschedasticity| assess the equality of variances for a variable calculated for two or more groups. It tests the null hypothesis that the population variances are equal (called homogeneity of variance or homoscedasticity)

## Devops
1. VM
2. Install Docker
Docker run ngnix

Map data volume
docker run -v /opt/datadir:/var/lib/mysql mysql
docker run -e <env_va>=val <image>
docker inspect <image>
  Confi:
  {Env:
  }
 
 Making new images 
 ------------------
 