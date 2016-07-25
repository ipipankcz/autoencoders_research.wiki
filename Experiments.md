Here, we describe experiments conducted within research. We will try to reproduce results from existing papers and produce our own results. 


# Learning Deep Representations for Graph Clustering 

First paper to go is [Learning Deep Representations for Graph Clustering](https://www.aaai.org/ocs/index.php/AAAI/AAAI14/paper/download/8527/8571) where authors build stacked autoencoders to get new nodes representation and apply k-means onto it. 


The core algorithm used in this paper looks like below:

![algorithm](http://autoencoders.s3.eu-central-1.amazonaws.com/graphEncoder.png)

Let's take a closer look. Algorithm consumes graph `G` with `n` nodes and its adjacency matrix (similarity matrix) `S` and produces k-means clustering result ([partition of a set](https://en.wikipedia.org/wiki/Partition_of_a_set)). 


There is a a pre-processing step (prior to main loop) that produces matrix `X` that is column-stochastic matrix (that may represent transition matrix of a random walk process). Columns of this matrix `X` are then interpret as single input vectors to stacked autoencoder - deep autoencoder (meaning it has many hidden layers) trained in a greedy fashion (we will soon find out what it means). 


## Main loop of the GraphEncoder method: 

Let's take a helicopter perspective on the main loop of the algorithm and get deeper to the core step by step. The main loop procedure starts with building and then training **three** layer **sparse** autoencoder with input data `X`.

### First (central, most important) step: building and then training three layer sparse autoencoder. 

This is the main component of this technique (also most expensive computationally). 


