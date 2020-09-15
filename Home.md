Welcome to the DeepPhenotypingHPO wiki!

We will go into more detail and show the workflow of our project. We make use of open source data and tools as much as possible

# HPO extraction

## Preprocessing
**1. Remove HTML artefacts** We remove html tags to get the raw text of a case study.  

**2. Remove special characters** Special characters & accents are removed to facilitate the NLP processing with the function _removeAccent()_  

**3. Typocorrection** We built our own typo correction algorithm: spellCheckerHPO.p  

**4. Expanding Acronyms** The acronyms were expanded with respect to the following dictionary: https://www.tabers.com/tabersonline/view/Tabers-Dictionary/767492/all/Medical_Abbreviations  

**5. Lemmatization** Lemmatization digest words with different inflections to the root form  

**6. Recognize Synonyms** HPO provides a synonym list however this list is incomplete. Certain tools like ClinPhen also have their own synonym database  

### Infer phenotypes
**Recognize phenotype in columns** Recognize boolean columns, and infer HPO based on presence as indicated by a boolean value (e.g. 'True', '1' or 'yes')

## Training
The HPO extraction tools are trained on the Bio-LARK data set, available from http://www.bio-lark.org/hpo_res.html (Accessed August 2020)

## Validation
The HPO extraction tools are compared and validated on the ACTG1 & ACTB case study collection  
  
 _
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