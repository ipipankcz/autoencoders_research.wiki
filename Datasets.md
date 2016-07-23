# MNIST 

Following [http://yann.lecun.com/exdb/mnist/](http://yann.lecun.com/exdb/mnist/): 

_The MNIST database of handwritten digits. It has a training set of 60,000 examples, and a test set of 10,000 examples. It is a subset of a larger set available from NIST. The digits have been size-normalized and centered in a fixed-size image._

Here, as we are after graph clustering, MNIST dataset will be represented as similarity matrices (possibly sparse) using the following approach: 

* MNIST original dataset will be feature-normalized to have zero mean and unit variance (each dimension will have zero mean - unit variance) 

* distance matrix will be calculated (Euclidean distance will be used) 

* similarity matrix will be derived based on gaussian similarity function 

* sparse K-nn matrices will be created (with different values of K) 

Let's do it. One option to quickly compute distance matrix is to use package called [Distances](https://github.com/JuliaStats/Distances.jl). Unfortunately in our case distance matrix is quite heavy 

`(60000 * 60000 * 64) / (1024 * 1024 * 1024)`

results in over 200 GB of memory (which is way beyond out memory limit). Instead, we need to compute its k-nn sparse version directly (looping over data points)

```julia 
# If not installed - add packages 
# Pkg.add("ProgressMeter"); Pkg.add("MNIST"); Pkg.add("Distances")

using MNIST
using Distances
using ProgressMeter

data, labels = MNIST.traindata();
# normalization 
data  = (data .- mean(data,2)) / std(data .- mean(data,2))

nrOfDataPoints = size(data,2)
K = 50;
distanceMatrix = spzeros(nrOfDataPoints, nrOfDataPoints);

progress = "Computing euclidean distances between elements...";
@showprogress 1 progress for i in 1:nrOfDataPoints
    distances = colwise(Euclidean(), data[:,i], data);
    neighbors = selectperm(distances, 1:(K+1));
    neighbors = neighbors[neighbors .!= i];
    distanceMatrix[neighbors,i] = distances[neighbors];    
end
```

It may take some time: `Computing euclidean distances between elements...  5%  ETA: 0:31:06` 

Once, computation is done, we can now map our distance matrix to similarity matrix - it is rather easy with the following: 

```
# define higher-order function - parametrized with gaussian sigma 
function gaussianSimilarity(sigma)
  return x -> exp((-x^2)/(2*sigma^2))
end 

sigma = 2.0;
similarityMatrix = map(gaussianSimilarity(sigma), distanceMatrix);
```





