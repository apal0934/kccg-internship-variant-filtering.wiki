# researcher.js
## Overview
researcher.js is just an aggregation of the following functions:
* consent2samples
* gene2variant
* annotate

## Input
```json
{
    "consentData": {
        "consentOrg": "integer ID of the organisation type",
        "consentPurpose": ["str", "array", "of", "DUO codes"],
        "consentHpos": ["str", "array", "of", "HPO codes", "for DS-XX", "(optional)"]
    },
    "gene2variantData": {
        "samples": ["str", "array", "of", "sample IDs", "to", "query"],
        "geneQuery": {
            "regions": "CSV,of,Chr:Start-End" OR,
            "genes": "CSV,of,gene,names"
        }
    },
    "filterData": {
        "alleleFreq": 0.02,
        "variantType": "both" OR "snp" OR "indel",
        "impact": "all" OR "high" OR "highmed",
        "clinvar": "/regex term to filter by/"
    }
}
```
## Description
1. Passes consent data to `consent2samples`, gets back a list of consenting samples
2. Passes those samples to `gene2variant` with the query, gets back a list of variants
3. Passes those variants to `annotate`, gets back aggregated stats on those variants
4. Sends the aggregated stats back
