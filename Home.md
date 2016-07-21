# Project goal 

Main goal of the project is to investigate how different types of autoencoders are suited for graph clustering (possibly large). 

The main inspiration for the project comes from paper titled: [Learning Deep Representations for Graph Clustering](https://www.microsoft.com/en-us/research/publication/learning-deep-representations-for-graph-clustering/) although other ideas/inspiration may appear and take over. 

## Recommended reads: 

### Deep learning / neural nets (overview):


 * [Learning Deep Architectures for AI By Yoshua Bengio](http://www.iro.umontreal.ca/~bengioy/papers/ftml_book.pdf)
 * [Deeplearning books - autoencoders chapter](http://www.deeplearningbook.org/contents/autoencoders.html)

### Papers to read/scan: 

* [Large-Scale Spectral Clustering on Graphs, Liu, Wang](https://www.microsoft.com/en-us/research/wp-content/uploads/2013/08/ijcai13escg.pdf)

    _In this paper we propose_
_an efficient clustering algorithm for largescale_
_graph data using spectral methods. The key_
_idea is to repeatedly generate a small number of_
_“supernodes” connected to the regular nodes, in order_
_to compress the original graph into a sparse_
_bipartite graph. By clustering the bipartite graph_
_using spectral methods, we are able to greatly improve_
_efficiency without losing considerable clustering_
_power_
* [Learning Deep Representations for Graph Clustering](https://www.aaai.org/ocs/index.php/AAAI/AAAI14/paper/download/8527/8571)

    _In this work, we explore the possibility
of employing deep learning in graph clustering.
We propose a simple method, which first learns a nonlinear
embedding of the original graph by stacked autoencoder,
and then runs k-means algorithm on the embedding
to obtain clustering result. We show that this
simple method has solid theoretical foundation, due to
the similarity between autoencoder and spectral clustering
in terms of what they actually optimize._    


* [Deep Linear Coding for Fast Graph Clustering](http://ijcai.org/papers15/Papers/IJCAI15-534.pdf)
    
    _In
this paper, we propose a deep structure with a linear
coder as the building block for fast graph clustering,
called Deep Linear Coding (DLC). Different
from conventional coding schemes, we jointly
learn the feature transform function and discriminative
codings, and guarantee that the learned codes
are robust in spite of local distortions_

    _On a large-scale
benchmark dataset (580K), our method runs 1500
times faster than the original spectral clustering._


http://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/viewPDFInterstitial/12423/11715
http://snap.stanford.edu/class/cs224w-2014/projects2014/cs224w-31-final.pdf
http://arxiv.org/pdf/1508.04306
http://arxiv.org/pdf/1509.00151
 * [Learning Deep Architectures for AI By Yoshua Bengio](http://www.iro.umontreal.ca/~bengioy/papers/ftml_book.pdf)
 * [Deeplearning books - autoencoders chapter](http://www.deeplearningbook.org/contents/autoencoders.html)



## Current vision of experiments to take (this may change)

Experiments will be floating around the following scheme: 

* input graph choice (probably based on similarity matrices of 'classical datasets')
* choosing landmarks (or folding/compressing graphs to limited number of 'supernodes') 

    the main challenge here is to investigate existing techniques and choose a 'proper' subset of these techniques for further experiments.
* getting reduced representation of input data based on autoencoders 

    review of existing autoencoders - what types of autoencoders have been already used for clustering? The element that varies the most between different types of them is regularization term - usually to achieve sparsity - but other techniques like "Denoising autoencoders" seem interesting too )
* k-means on "coding" (encoder output) 
* evaluation ('classical' evaluation metrics will be used here)    

