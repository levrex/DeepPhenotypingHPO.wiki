# Minor
## 1. Stringent scraping
Currently the webscraper/parser extracts everything it can find. It is very sensitive. For example, it regularly extracts more figures/tables than you are interested in. However, to ensure a universal scraping technique you should be careful when adjusting the screening process. You could also apply a filter afterwards that automatically deletes the fake images/tables (e.g. an icon image of 10kb is likely not an interesting figure). 

## 2. Failure analysis
To complement the error analysis, we would also like to perform a failure analysis. Whereby we examine possible solutions to each error from the extensive analysis. 

# Major
## 1. Implement an Online-learning algorithm (e.g. Passive Aggressive Classifier)
If you have access to a large trainingsset, it would probably be beneficial to train an online-learning algorithm. Passive Aggressive Classifier is one of the few machine learning algorithms that employs online-learning. It has the possibility to read a continuous stream of case studies. Allowing researchers to provide new annotated case studies to the algorithm if they deem the current model insufficient. The fact that users can contribute to the training, will gradually improve the performance as it encompassess more and more of the heterogeneity. 

## 2. Improve Prioritization
One of the criticisms raised against phenotype standardization with HPO is that is not very precise. For example, Interstitial lung disease (ILD) in pediatric children maps to the generic concept Interstitial pulmonary abnormality (HP:0006530) even though infantile ILD is very rare and wholly different from that in adults.  

To address this issue we would suggest to complement the HPO-code by reporting a temporal property to account for the age of onset. Additionally, the severity should be reported as well to aid in providing useful insight.  

Ideally, we would also like to weigh the phenotypes that are difficult to assess. For example: muscle weakness (difficult to assess) -> not taken into account during prioritisation

## 3. Phenopposites

Improve semantic similarity matching to ensure that phenotypes like small liver & enlarged liver are not considered to be similar (even though they are close in the tree): https://github.com/drseb/phenopposites 

## 4. Parsing
In addition to titles. Keep track of other elements like: Quotations, Italicization, acronyms, hyphenation etc..

## 5. Ensemble
Combine the different HPO-screening tools (PhenoTools) into an ensemble with majority voting

## 6. Entity Linking
Visit the [entity linking](https://github.com/levrex/DeepPhenotypingHPO/wiki/Entity-Linking#current-implementation) page for more information on how to improve 

## 7. Network construction
Build a network rather than using clustering. (In literature network Network construction has seen major improvements)