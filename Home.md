# Project goal 

Main goal of the project is to investigate how different types of autoencoders are suited for graph clustering (possibly large). 

The main inspiration for the project comes from paper titled: [Learning Deep Representations for Graph Clustering](https://www.microsoft.com/en-us/research/publication/learning-deep-representations-for-graph-clustering/) although other ideas/inspiration may appear and take over. 

## Current vision of experiments to take (may change)

Experiments will be floating around the following scheme: 

1. input graph choice (probably based on similarity matrices of 'classical datasets')
2. choosing landmarks (or folding/compressing graphs to limited number of 'supernodes') - the main challenge here is to investigate existing techniques and choose a 'proper' subset of these techniques for further experiments.
3. review of existing autoencoders - what types of autoencoders have been already used for clustering? The element that varies the most between different types of them is regularization term (usually to achieve sparsity) - but other techniques like "Denoising autoencoders" (where input is a bit changed) seem interesting too 
4. after choosing subset of autoencoders to experiment with, the next phase is to apply them to previously chosen datasets to get the "coding" - new representation of data 
5. k-means on "coding" 
6. evaluation ('classical' evaluation metrics will be used here)    


## Recommended reads: 

### Deep learning / neural nets (overview):


 * [Learning Deep Architectures for AI By Yoshua Bengio](http://www.iro.umontreal.ca/~bengioy/papers/ftml_book.pdf)
 * [Deeplearning books - autoencoders chapter](http://www.deeplearningbook.org/contents/autoencoders.html)


### Inspirational 