# Method description 


Instead of training stacked autoencoders in a greedy fashion, here we train one deep autoencoder at a time using Adam optimization algorithm. We don't use any regularization error component  - just pure reconstruction error. 


## Experiments 

First tiny dataset to experiment with is [wine dataset](https://archive.ics.uci.edu/ml/machine-learning-databases/wine/wine.data):

Dataset consists of 178 vectors each composed of 13 dimensions (each observation classified to one of three groups).

We will perform different experiments (they will differ mostly in a data pre-processing phase). We will compare autoencoder with Spectral Clustering (Weiss, Jordan, 2001). 

### Experiment \#1 

This experiments tries to mimic experiments held in [Learning Deep Representations for Graph Clustering](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/5BAAAI20145D20DNN20for20Graph20Cut.pdf) meaning we blindly repeat the procedure of building similarity matrix 

1. normalize initial data matrix X such that each feature is normally distributed 
2. construct cosine similarity matrix S 
3. input matrix: X = D^(-1) * S 


Autoencoder: 

encoder: 178 -> sigmoid activation -> 25 -> sigmoid activation -> 12 -> sigmoid activation -> 5 

decoder: 5 -> sigmoid activation -> 178

Optimization algorithm: Adam with default hyperparameters 


Using matrix constracted in such manner we get the following results: 

Autoencoder NMI (mean after 50 experiments): 0.45 

spectral clustering NMI (mean after 50 experiments): 0.84

We can see two possible reasons for failure - first, extra information on a diagonal may make it harder for a network to learn parameters, second - as our output decoder layer is sigmoid network expects data to be from range (0-1) - here normalized cosine similarities are low and it is difficult for the network to learn parameters using sigmoid 

**FAIL**


### Experiment \#2

In this experiment we will try to fix the problem above and in addition to the routine above we will add 2 extra steps (for autoencoder): zeroing out diagonal entries + normalizing columns of X to meet:  min(column) = 0 and max(column) = 1 - making use of sigmoid at the decoder end. 


The procedure of building similarity matrix for spectral clustering is: 

1. normalize initial data matrix X such that each feature is normally distributed 
2. construct cosine similarity matrix S 
3. input matrix: X = D^(-1) * S 


Same routine for Autoencoder:

1. normalize initial data matrix X such that each feature is normally distributed 
2. construct cosine similarity matrix S 
3. input matrix: X = D^(-1) * S 
4. zero out X diagonal 
5. for each entry c of a column C perform: c = [c - min(C)] / max(C)

Again, autoencoder is given by: 

encoder: 178 -> sigmoid activation -> 25 -> sigmoid activation -> 12 -> sigmoid activation -> 5 

decoder: 5 -> sigmoid activation -> 178

Optimization algorithm: Adam with default hyperparameters 

Autoencoder NMI (mean after 50 experiments): 0.826

spectral clustering NMI (mean after 50 experiments): 0.84

**Not bad**


### Experiment \#3

In this experiment we will try to construct simlarity matrix in a different way. First we will build euclidean distance matrix and then map it to similarity matrix through gaussian kernel. 

Given data matrix X we proceed in a following way:

1. normalize initial data matrix X such that each feature is normally distributed 
2. construct euclidean distance matrix 
3. construct similarity matrix S via gaussian kernel with bandwidth 0.1 
4. zero out diagonal entries 



Again we run spectral clustering (on S) and deep autoencoder with Adam optimizer: 


Autoencoder NMI (mean after 50 experiments): 0.876

spectral clustering NMI (mean after 50 experiments): 0.855 

**GOOD**






