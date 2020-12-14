## 1. Case study pipeline

### 1.1 Scrape Case Study (_scrapeCaseStudy()_)
**1. Provide Link** - User can provide a link to the article and employ the _scrapingCaseStudy()_ function

**2. Provide HTML** - User can download webpage with CTRL+S (select option to only download the raw HTML) and supply it to the _scrapingCaseStudyHTML()_ function

**3. Provide Login details + Link ** - User can provide link + login details (to library) to gain access to papers behind a paywall with the _scrapingCaseStudyLOGIN()_ function

***

### 1.2 Parse Case study (_parseCaseStudy()_)
**1. Remove HTML artefacts** We remove html tags with _regex_cleaning()_ to get the raw text of a case study. Only the headers of the text (h1 to h6) are preserved. With _extract_custom_headers()_ the user can extract additional headers (custom div classes), which can also be preserved when supplied to _regex_cleaning()_.

**2. Remove special characters** Special characters & accents are removed to facilitate the NLP processing with the function _removeAccent()_  

**3. Typocorrection** We built our own typo correction algorithm: spellCheckerHPO.p  

**4. Expanding Acronyms** There are multiple ways to expand the acronyms. 
1. Utilize general list of acronyms: https://www.tabers.com/tabersonline/view/Tabers-Dictionary/767492/all/Medical_Abbreviations  
2. Automatically identify acronyms: Acronyms are identified from the format free text. The function _find_acronyms()_ automatically builds a dictionary of acronyms. 

**5. Lemmatization** Lemmatization digest words with different inflections to the root form  

**6. Recognize Synonyms** HPO provides a synonym list however this list is incomplete. Certain tools like ClinPhen also have their own synonym database  

***

### 1.3 Screen Case Study 

#### 1.3.1 Main Text 
**First screening:** Highlight the phenotypic rich regions 
- Function: _screenCaseStudy()_

**Second screening:** Screen Main text for phenotypes - link every phenotype to the corresponding HPO-id, Confidence and Patient-Id
- Function: _phenotypeCaseStudy()_

#### 1.3.2 Tables
**Transposed Table recognition:** Identify structure of the table. The two accepted formats are polar opposites: 
1. Patients mapped horizontally in the header as independent columns and phenotypes on the rows
2. Patients organized in a single patient identifier column, with phenotypes featured on remaining columns (Transposed)

**Binary column/row recognition:** Recognize phenotypes in the column or row name and infer HPO based on presence as implied by a boolean value (e.g. 'True', '1' or 'yes') 

**Explicit screening:** Recognize phenotypes described explicitly in the rows and/ or columns

**Patient Identifier recognition:** Recognize the patient identifier column, to link the phenotypes to the correct patient 

***
### 1.4 Annotating Case Study
**Entity Linking:** Phenotypes are linked to the patients described in the case study. There currently exist two ways to identify the entities in the text: 
1. Unsupervised rulebased : The tool automatically defines the individuals in the text based on rules that were constructed on a selection of case studies.
2. Supervised : The user can provide a list of entities, this often results in more accurate phenotypic profiles  

**Building Phenotypic Profiles:** Once the tool is finished annotating it returns a table with the phenotypic profiles per patient. This standardized format can directly be supplied to the Deep Phenotyping tool.

#### Normalization: recognize duplicate patients
Function _merge_duplicate_keys()_ recognizes and removes duplicates, by summarizing the phenotypic profile and assigning it to a single patient.

***
### 1.5 Output
![Phenotool folder structure](https://raw.githubusercontent.com/levrex/DeepPhenotypingHPO/master/wiki/PhenotoolFolderStructure.png)
The figure above depicts the output after performing a case study extraction. The results of each step are saved seperately.

## 2. HPO extraction model  
We have compared several different HPO extraction models, namely: [Neural Concept Recognizer](https://github.com/ccmbioinfo/NeuralCR), [txt2hpo](https://pypi.org/project/txt2hpo/), [Clinphen](https://pypi.org/project/clinphen/) and [Scispacy](https://github.com/allenai/scispacy)

### 2.1 Training data
The HPO extraction tools are trained on the Bio-LARK data set, available from http://www.bio-lark.org/hpo_res.html (Accessed August 2020)

### 2.2 Validation data
The HPO extraction tools are compared and validated on the ACTG1 & ACTB case study collection  
