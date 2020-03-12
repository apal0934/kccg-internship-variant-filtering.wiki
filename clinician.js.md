# clinician.js
## Overview
clinician.js is just an aggregation of other functions:
* gene2variant
* annotate

So while you could call `gene2variant` and then pass its data into `annotate` yourself, clinician.js does it for you.

## Input
```json
{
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

Yeah it's gross.

## Description
Pretty simple
1. Passes sample IDs and query data to `gene2variant`
2. Retrieves variants from callback, passes the variants to `annotate`
3. Adds some stats to the final response about how many it's filtered
4. Sends response
 