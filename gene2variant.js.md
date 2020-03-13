## Overview
gene2variant takes in a list of sample IDs, and either a list of chromosomal regions or a list of gene names, and returns the variants in the samples in those regions or genes.

## Input
```json
{
    "samples": ["str", "array", "of sample IDs"],
     "geneQuery": {
         "regions": "CSV,of,Chr:Start-End" OR,
         "genes": "CSV,of,gene,names"
     }
}
```

## Description
Vectis only accepts queries on chromosomal positions. If the data given was `regions`, perfect, it's already in chromosomal positions:
1. Split `regions` CSV elements into three arrays for `chromosomes`, `starts` and `ends`
2. Query Vectis for all variants in those regions for the given sample IDs
3. Return the variants

For gene names, they first need to be translated to chromosomal positions. This is done via the elastic search:
1. For each gene, make a promise on the translation
2. Execute all promises, when all finished, sort each of them into `chromosome`, `start` and `end
3. Query Vectis for all variants in those positions for the given sample IDs
4. Return the variants
