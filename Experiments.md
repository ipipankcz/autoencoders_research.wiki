Here, we describe experiments conducted within research. We will try to reproduce results from existing papers and produce our own results. 


# Learning Deep Representations for Graph Clustering 

First paper to go is [Learning Deep Representations for Graph Clustering](https://www.aaai.org/ocs/index.php/AAAI/AAAI14/paper/download/8527/8571) where authors build stacked autoencoders to get new nodes representation and apply k-means onto it. 


The core algorithm used in this paper looks like below:
(please ignore equation (6) for now - it is explained below) 

![algorithm](http://autoencoders.s3.eu-central-1.amazonaws.com/graphEncoder.png)


Let's take a closer look. Algorithm consumes graph `G` with `n` nodes and its adjacency matrix (similarity matrix) `S` and produces k-means clustering result ([partition of a set](https://en.wikipedia.org/wiki/Partition_of_a_set)). 


There is a a pre-processing step (prior to main loop) that produces matrix `X` that is column-stochastic matrix (that may represent transition matrix of a random walk process). Columns of this matrix `X` are then interpret as single input vectors to stacked autoencoder - deep autoencoder (meaning it has many hidden layers) trained in a greedy fashion (we will soon find out what it means). 


## Main loop of the GraphEncoder method: 

Let's take a helicopter perspective on the main loop of the algorithm and get deeper to the core step by step. The main loop procedure starts with building and then training **three** layer **sparse** autoencoder with input data `X`.

### First (central, most important) step: building and then training three layer sparse autoencoder. 

This is the main component of this technique (also most expensive computationally). The purpose of this step is to later treat hidden layer outputs (values computed by hidden layer) as input for autoencoder in the next iteration (here is where deepness kicks in, our encoders are stacked one on another and trained in greedy-wise fashion)
  
There is a couple of things that has to be considered/pointed out here:

Let's start with **single autoencoder network architecture**. Authors mention their network is 3-layer autoencoder which we can decode into scheme like 

`input layer` => `hidden layer` => `output layer`


Another important bit is **number of hidden neurons** in single autoencoder. This is a parameter (and authors do not provide number of neurons in hidden layers). 

The next thing to consider when thinking of single autoencoder is a neuron activation functions. Authors do not provide exactly what types of activations they tried, they mention `sigmoid` and `tanh` as possible examples of activations (being a clue these particular activations were used). 

Yet another thing is error/cost function (mysterious equation (6)):

![error](https://s3.eu-central-1.amazonaws.com/autoencoders/error.png)

First (left) compoenent is 'classical' reconstruction error (input and outlayer has the same size), `n` is number of nodes in a graph `G`. Second component is the sparsity regularizatiom term (read [more](http://ufldl.stanford.edu/wiki/index.php/Autoencoders_and_Sparsity)) with `beta` being hyper-parameter. 

Cost/error function minimization is done via (most probably - authors mention SGD) stochastic gradient descent and backpropagation. 

 
### Using hidden layer output values as input 

The next step is to produce hidden output vector for each elements of input data and form the embedding that serves as input for the next loop iteration (number of iterations is parametrized with `Gamma`


## Final step - k-means 

Given final embedding, authors run k-means algorithm 


## Thoughts on possible improvements: 

One way to possibly improve the results is to train the network in non-greedy fashion (possibly with greedy pre-training). Another possibility is to feed  autoencoder  with `X^k` (with small `k`) instead of `X` 



 


