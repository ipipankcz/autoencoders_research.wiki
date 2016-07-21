Table of Contents
=================

    * [Project goal](#project-goal)
    * [Recommended reads:](#recommended-reads)
      * [Deep learning / neural nets (overview):](#deep-learning--neural-nets-overview)
      * [Papers to read/scan:](#papers-to-readscan)
    * [Current vision of experiments to take (this may change)](#current-vision-of-experiments-to-take-this-may-change)
    * [Datasets sources](#datasets-sources)
    * [Software](#software)

## Project goal 

Main goal of the project is to investigate how different types of autoencoders are suited for graph clustering (possibly large). 

The main inspiration for the project comes from paper titled: [Learning Deep Representations for Graph Clustering](https://www.microsoft.com/en-us/research/publication/learning-deep-representations-for-graph-clustering/) although other ideas/inspiration may appear and take over. 

`next step: to produce similarity/adjacency matrices for experiments + describe and link them here`

## Recommended reads: 

### Deep learning / neural nets (overview):


 * [Learning Deep Architectures for AI By Yoshua Bengio](http://www.iro.umontreal.ca/~bengioy/papers/ftml_book.pdf)
 * [Deeplearning books - autoencoders chapter](http://www.deeplearningbook.org/contents/autoencoders.html)
 * [Deep learning tutorial - python](http://deeplearning.net/tutorial/deeplearning.pdf)
 * [Machine learning subreddit](www.reddit.com/r/machinelearning) 

    level of subsribers vary from absolute beginners to [top researchers](https://www.reddit.com/r/MachineLearning/comments/1ysry1/ama_yoshua_bengio/)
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


* [Deep Neural Networks for Learning Graph Representations] (http://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/viewPDFInterstitial/12423/11715)

    _In this paper, we propose a novel model for learning graph_
_representations, which generates a low-dimensional vector_
_representation for each vertex by capturing the graph structural_
_information. Different from other previous research efforts,_
_we adopt a random surfing model to capture graph_
_structural information directly, instead of using the samplingbased_
_method for generating linear sequences proposed by_
_Perozzi et al. (2014)._

* [Stanford CS224 course student project - Deep Learning with K-Means
Applied to Community Detection in Networks](http://snap.stanford.edu/class/cs224w-2014/projects2014/cs224w-31-final.pdf)

    _In this project we will create a new processing pipeline for nonoverlapping_
_community detection in network structures based_
_entirely on K-Means. We will show that this approach is similar_
_to a traditional Deep Learning auto-encoder in its ability to learn_
_useful representations of the original data in a lowerdimensional_
_space, making the data clustering task easier to_
_accomplish. _

* [Deep clustering: Discriminative embeddings for
segmentation and separation](http://arxiv.org/pdf/1508.04306)

    _We address the problem of acoustic source separation in a deep learning framework_
_we call “deep clustering”. Rather than directly estimating signals or masking_
_functions, we train a deep network to produce spectrogram embeddings that are_
_discriminative for partition labels given in training data._


* [Learning A Task-Specific Deep Architecture For Clustering](http://arxiv.org/pdf/1509.00151)

    _In this paper, we propose to emulate the sparse coding-based clustering_
_pipeline in the context of deep learning, leading to a carefully_
_crafted deep model benefiting from both. A feed-forward network_
_structure, named TAGnet, is constructed based on a graphregularized_
_sparse coding algorithm_

* [Semi-supervised Spectral Clustering withautomatic propagation of pairwise constraints](https://www.dropbox.com/s/szl7vkgy2kbzf9x/CBMI2015_Draft_Paper.pdf?dl=0) 

     _In  this  context,  this  paperstudies the impact of pairwise constraints to unsupervisedSpec-tral Clustering. We introduce a new generalization  of constraintpropagation which maximizes partitioning quality while reducingannotation costs. Experiments show the efficiency of the proposedscheme._

* [Auto-Encoding Variational Bayes](https://arxiv.org/pdf/1312.6114v10.pdf)

    _We introduce a stochastic variational inference_
_and learning algorithm that scales to large datasets and, under some mild differentiability_
_conditions, even works in the intractable case. Our contributions is_
_two-fold. First, we show that a reparameterization of the variational lower bound_
_yields a lower bound estimator that can be straightforwardly optimized using standard_
_stochastic gradient methods. Second, we show that for i.i.d. datasets with_
_continuous latent variables per datapoint, posterior inference can be made especially_
_efficient by fitting an approximate inference model (also called a recognition_
_model) to the intractable posterior using the proposed lower bound estimator._
_Theoretical advantages are reflected in experimental results._

* [Tutorial on Variational Autoencoders](http://arxiv.org/pdf/1606.05908v1.pdf)

    _This tutorial introduces the_
_intuitions behind VAEs, explains the mathematics behind them, and_
_describes some empirical behavior. No prior knowledge of variational_
_Bayesian methods is assumed._



## Current vision of experiments to take (this may change)

Experiments will be floating around the following scheme: 

* input graph choice (probably based on similarity matrices of 'classical datasets')
* choosing landmarks (or folding/compressing graphs to limited number of 'supernodes') 

    the main challenge here is to investigate existing techniques and choose a 'proper' subset of these techniques for further experiments.
* getting reduced representation of input data based on autoencoders 

    review of existing autoencoders - what types of autoencoders have been already used for clustering? The element that varies the most between different types of them is regularization term - usually to achieve sparsity - but other techniques like "Denoising autoencoders" seem interesting too )
* k-means on "coding" (encoder output) 
* evaluation ('classical' evaluation metrics will be used here)    


## Datasets sources

 * [SNAP](https://snap.stanford.edu/data/)
    database of large graphs from Stanford
 * [MNIST](http://yann.lecun.com/exdb/mnist/)
    collection of handwritten digits 
 * [DBLP](http://www.informatik.uni-trier.de/ ley/db/)
    collection of bibliographic information on major computer science journals and proceedings
 * [IMDB](http://www.imdb.com/interfaces)
    Internet movie db - monthly dumb
 * [20 newsgroup](http://qwone.com/~jason/20Newsgroups/)
    collection of approximately 20,000 newsgroup documents, partitioned (nearly) evenly across 20 different newsgroups

## Software

* [TensorFlow with python API](https://www.tensorflow.org/)