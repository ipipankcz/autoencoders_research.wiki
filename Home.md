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
* [](https://www.aaai.org/ocs/index.php/AAAI/AAAI14/paper/download/8527/8571)
http://ijcai.org/papers15/Papers/IJCAI15-534.pdf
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

