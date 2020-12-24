# Minor
## 1. Stringent scraping
Currently the webscraper/parser extracts everything it can find. It is very sensitive. For example, it regularly extracts more figures/tables than you are interested in. However, to ensure a universal scraping technique you should be careful when adjusting the screening process. You could also apply a filter afterwards that automatically deletes the fake images/tables (e.g. an icon image of 10kb is likely not an interesting figure). 

# Major
## 1. Improve Prioritization
One of the criticisms raised against phenotype standardization with HPO is that is not very precise. For example, Interstitial lung disease (ILD) in pediatric children maps to the generic concept Interstitial pulmonary abnormality (HP:0006530) even though infantile ILD is very rare and wholly different from that in adults.  

To address this issue we would suggest to complement the HPO-code by reporting a temporal property to account for the age of onset. Additionally, the severity should be reported as well to aid in providing useful insight.  

Ideally, we would also like to weigh the phenotypes that are difficult to assess. For example: muscle weakness (difficult to assess) -> not taken into account during prioritisation

## 2. Phenopposites

Improve semantic similarity matching to ensure that phenotypes like small liver & enlarged liver are not considered to be similar (even though they are close in the tree): https://github.com/drseb/phenopposites 

## 3. Parsing
In addition to titles. Keep track of other elements like: Quotations, Italicization, acronyms, hyphenation etc..

## 4. Ensemble
Combine the different HPO-screening tools (PhenoTools) into an ensemble with majority voting

## 5. Entity Linking
Visit the [entity linking](https://github.com/levrex/DeepPhenotypingHPO/wiki/Entity-Linking#current-implementation) page for more information on how to improve 

## 6. Network construction
Build a network rather than using clustering. (In literature network Network construction has seen major improvements)