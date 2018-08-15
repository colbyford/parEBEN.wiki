# How to use the parEBEN package

## Load in libraries
```R
library(parEBEN)
library(EBEN)
```
## Initialize parallelization
### Using `doParallel`
```R
library(doParallel)
cl <- makeCluster(8)
registerDoParallel(cl)
```
### Using `doMPI`
```R
library(doMPI)
if (!identical(getDoParName(), 'doMPI')) {
  cl <- startMPIcluster(count=256,verbose=TRUE)
  registerDoMPI(cl)
}
```
### Using `doSNOW`
```R
library(doSNOW)
cl <- makeMPIcluster(256)
registerDoSNOW(cl)
```

## Create small sample matrix for testing
```R
data(BASIS)
data(y)
n = 50
k = 100
BASIS = BASIS[1:n,1:k]
y  = y[1:n]
```

## Find optimal hyperparameter values using `CrossValidate`
```R
parEBENcv <- CrossValidate(BASIS,
                           y,
                           nFolds = 3,
                           Epis = "no",
                           prior = "gaussian",
                           search = "global")
```

## Use the optimal values in the EBEN model
```R
EBENoutput <- EBelasticNet.Gaussian(BASIS,
                                    y,
                                    lambda = parEBENcv$lambda.optimal,
                                    alpha = parEBENcv$alpha.optimal,
                                    Epis = "no",
                                    verbose = 1)
```