# Difficulty with Entity linking
The current literature presents a variety of tools to perform entity linking. However, most of these tools are designed for screening electronical health records/ patient dossiers rather than case studies. While these tools can recognize negated phenotypes and family members, they are not designed to differentiate between patients within a narrative!

## Contextual properties
Which is why we leveraged [Spacy](https://spacy.io/), [Negex](https://pypi.org/project/negspacy/) & [Clinphen](https://pypi.org/project/clinphen/) to build a powerful custom entity linking tool
Many contextual properties were gathered for each phenotype (d_pheno) to ensure a trusthworthy prediction, see parameters below: 
- negated = wheter or not phenotype is negated (as inferred by Negex & spacy)
- flags = collection of trigger words found in sentence (e.g. brother, literature, healthy)
- section = section in case study where phenotype is found (e.g. introduction, results, references)
- relevant = wheter or not phenotype is amibiguous (judged according to section where phenotype is found)

Additionally, we have two contextual parameters for patients (d_patient_ids):
- section = section in case study where phenotype is found (e.g. introduction, results, references)
- is_title = indicates whether or not the patient name / identifier can lay claim on an entire paragraph by being mentioned in a header.

## Current Implementation
For the current implementation it is important to establish the following concepts:
1. Pro-flags : Patients are identified with a so called pat flag (e.g. individual, patient, proband) followed by a number or tag (#/@)
- Patients claim the proceeding neighbourhood within the clinical narrative as their territory  
- Once a pro-flag is identified the dominant patient rapidly colonizes the narrative, until an anti-flag breaks its streak
2. Anti-flags : Triggers that disrupt the 'reign' of the previously intercepted entity:
- family flags : the narrative switches its focus to phenotypes of family members rather than the patient 
- hypothetical flags : the narrative starts hypothesizing, any phenotypes found here should not contribute to the profile building (these are frequently found in the discussion section)
- newline ('\n') : indicates the start of a new paragraph


The patients are linked with the following function: _mass_flagging()_

## Future improvements
Ideas to improve the process:
- Provide termination triggers (to terminate the streak of a patient's influence)
- Utilize the trigger words / flags as criteria
- Grant more power to patient identifier if it is found in paragraph (in_title parameter)