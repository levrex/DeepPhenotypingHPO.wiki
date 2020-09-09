Welcome to the DeepPhenotypingHPO wiki!

We will go into more detail through the workflow of our project. We mostly make use of open source data.

# HPO extraction

## Preprocessing
### 1. Remove HTML artefacts
We remove html tags to get the raw text of a case study.
### 2. Typocorrection
We built our own typo correction algorithm: spellCheckerHPO.p
### 3. Expanding Acronyms
The acronyms were expanded with respect to the following dictionary: https://www.tabers.com/tabersonline/view/Tabers-Dictionary/767492/all/Medical_Abbreviations
### 4. Lemmatization
Lemmatization digest words with different inflections to the root form 
### 5. Recognize Synonyms
HPO provides a synonym list however this list is incomplete. Certain tools like ClinPhen also have their own synonym database

## Training
The HPO extraction tools are trained on the Bio-LARK data set, available from http://www.bio-lark.org/hpo_res.html (Accessed August 2020)