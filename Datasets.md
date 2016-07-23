# MNIST 

Citing [http://yann.lecun.com/exdb/mnist/](http://yann.lecun.com/exdb/mnist/): 

_The MNIST database of handwritten digits. It has a training set of 60,000 examples, and a test set of 10,000 examples. It is a subset of a larger set available from NIST. The digits have been size-normalized and centered in a fixed-size image._

Here, as we are after graph clustering, MNIST dataset will be represented as similarity matrices (possibly sparse) using the following approach: 

* MNIST original dataset will be feature-normalized to have zero mean and unit variance (each dimension will have zero mean - unit variance) 

* distance matrix will be calculated (Euclidean distance will be used) 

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
data  = (data .- mean(data,2)) / std(data .- mean(data,2));

nrOfDataPoints = size(data,2);
K = 50;
similarityMatrix = spzeros(nrOfDataPoints, nrOfDataPoints);

progress = "Computing euclidean distances between elements...";
@showprogress 1 progress for i in 1:nrOfDataPoints
    distances = colwise(Euclidean(), data[:,i], data);
    neighbors = selectperm(distances, 1:(K+1));
    neighbors = neighbors[neighbors .!= i];
    similarityMatrix [neighbors,i] = 1;    
end
```

It may take some time: `Computing euclidean distances between elements...  5%  ETA: 0:31:06` 

Very last thing to do is saving our matrices in matlab format with [MAT.jl](https://github.com/simonster/MAT.jl):

```julia 
matlabFile = matopen("$YOUR_PATH/mnist.mat", "w")
write(matlabFile, "similarityMatrix", similarityMatrix);
write(matlabFile, "labels", labels);
close(matlabFile)
```

MNIST (binary) similarity matrix (or just adjacency matrix) can be downloaded from [here](https://www.dropbox.com/s/7tbjnrpuehvssbj/mnist.mat?dl=0)


# DBLP 

_The DBLP computer science bibliography provides a comprehensive list of research papers in computer science. We construct a co-authorship network where two authors are connected if they publish at least one paper together. Publication venue, e.g, journal or conference, defines an individual ground-truth community; authors who published to a certain journal or conference form a community._

We will access DBLP dataset via [SNAP](https://snap.stanford.edu/data/com-DBLP.html). In particular, we are after [this](https://snap.stanford.edu/data/bigdata/communities/com-dblp.ungraph.txt.gz) file containing network connections. 



Our task now is a bit easier because the dataset is almost ready (if not just ready) to use. After unpacking and opening txt file its content looks like:

```
# Undirected graph: ../../data/output/dblp.ungraph.txt
# DBLP
# Nodes: 317080 Edges: 1049866
# FromNodeId	ToNodeId
0	1
0	2
0	4519
0	23073
0	33043
0	33971
0	75503
0	101215
0	120044
0	123880
0	124002
0	206567
0	274042
0	369692
0	411025
0	413808
1	2
1	5915
1	7741
1	7852
1	7979
```

Header (commented section) provides meta data on a dataset and each (uncommented) row indicates a symmetric connection between indices, for example first row
```
0	1
```
means a **symmetric** connection between objects indexed with 0 and 1. 

One tiny problem here is that even though we know the exact number of objects in a graph indices goes beyond that number, for example
```
0	413808
``` 

We need to find a mapping between indices in a file and 'proper' indices for our resulting future matrix -  `1:317080`. This requires a two full file scan (building a dictionary/mapping + building matrix), but that is not a big deal as file has 'only' about mln entries. 


here is the simple function to do so: 


```julia
using MAT
using ProgressMeter

function readSparseBinaryMatrixFromSNAP(filename)
    f = open(filename)

    # this part is for progress meter
    seekend(f)
    fileSize = position(f)
    seekstart(f)
    progressMapping = Progress(fileSize, 1, "Building indices mapping...")

    #creating a mapping
    indicesMapping = Dict{Int, Int}();
    i = 1
    while !eof(f)
        fileline = readline(f)
        if fileline[1] == '#'
            continue
        end
        matches = matchall(r"\d+", fileline)
        indexLeft = parse(Int,matches[1]);
        indexRight = parse(Int,matches[2]);
        if !haskey(indicesMapping, indexLeft)
            indicesMapping[indexLeft] = i
            i = i + 1
        end

        if !haskey(indicesMapping, indexRight)
            indicesMapping[indexRight] = i
            i = i + 1
        end
        update!(progressMapping, position(f))
    end

    #  reset file position to ist beginning
    seekstart(f)
    binaryMatrix = spzeros(i - 1, i - 1);
    # this part is for progress meter
    progressMatrix = Progress(fileSize, 1, "Building binary matrix ...")

    #build final matrix
    while !eof(f)
        fileline = readline(f)
        if fileline[1] == '#'
            continue
        end
        matches = matchall(r"\d+", fileline)
        indexLeft = parse(Int,matches[1]);
        indexRight = parse(Int,matches[2]);
        binaryMatrix[indicesMapping[indexLeft], indicesMapping[indexRight]] = 1
        update!(progressMatrix, position(f))
    end

    # close file
    close(f)
    return binaryMatrix;
end
```

Function does not assume matrix symmetry so we need to take care of it outside 

```julia
binaryMatrix = readSparseBinaryMatrixFromSNAP("$YOUR_PATH/com-dblp.ungraph.txt");
# symmetry 
similarityMatrix = binaryMatrix + binaryMatrix' 
```

Finally we can save our sparse matrix using matlab format again

```julia 
using MAT;
matlabFile = matopen("$YOUR_PATH/dblp.mat", "w")
write(matlabFile, "similarityMatrix", similarityMatrix);
close(matlabFile)
```

Again, final similarity matrix can be found [here](https://www.dropbox.com/s/hytiz5zw7dltmyy/dblp.mat?dl=0)

