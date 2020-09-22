Welcome to the DeepPhenotypingHPO wiki!

We will go into more detail and show the workflow of our project. We make use of open source data and tools as much as possible


# Deep Phenotyping - Clustering Approach  

## Calculating Clinical Similarity
### Plain Binary comparison
Calculate the clinical similarity / distance based on the boolean vectors (doesn't require the structure of the HPO DAG). Example metrics:  
**Hamming**  
**Dice**  
**Jaccard**  

### Semantic Similarity
Calculate clinical similarity while taking semantic similarity into account (requires the HPO DAG). Example metrics:  
**HRSS**