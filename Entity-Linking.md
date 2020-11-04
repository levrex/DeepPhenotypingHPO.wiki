The current literature presents a variety of tools to perform entity linking. However, most of these tools are designed for screening electronical health records/ patient dossiers rather than case studies. While these tools can recognize negated phenotypes and family members, these tools are not designed to differentiate between patients within a narrative!

Which is why we built a custom entity linking tool. We leveraged spacy, Negex & intergrated some functions from clinphen to 
Many contextual properties were gathered to ensure a trusthworthy prediction, see parameters below: 
- negated = wheter or not phenotype is negated (as inferred by Negex & spacy)
- flags = collection of trigger words found in sentence (e.g. brother, literature, healthy)
- section = section in case study where phenotype is found (e.g. introduction, results, references)
- relevant = wheter or not phenotype is amibiguous (judged according to section where phenotype is found)

Ideas to improve the process:
- Utilize the trigger words / flags as criteria
-  