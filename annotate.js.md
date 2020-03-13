The behemoth.

## Overview
annotate takes in:
1. Variants
2. Filtering parameters

Annotates the variants with VEP, filters them with Filter VEP, and either returns the variants themselves in the case of a clinician, or returns the aggregate stats in the case of a researcher.

## Input 
* geneData - the object returned from VSAL
* filterData:
```json
"filterData": {
        "alleleFreq": 0.02,
        "variantType": "both" OR "snp" OR "indel",
        "impact": "all" OR "high" OR "highmed",
        "clinvar": "/regex term to filter by/"
    }
```
* aggregate - bool

## Description
1. Sort variants ascending by chromosome, breaking ties on the start position
    * This speeds up VEP considerably
1. Filter variants by allelic frequency
    * This data is given by VSAL, it filters the most out of any option, significantly reduces the amount of work VEP has to do
1. Format the variants from Vectis into the VEP data format and save to file
1. Construct the bash command for running VEP with the correct parameters
1. Construct the filtering command (this is atrocious code)
1. Actually run the command
1. Remove the descriptions of values from the output and isolate the header
1. Annotate each variant with the values from the header and the corresponding data
1. If clinician, just return the annotated variants
1. If researcher, aggregate the stats and return the stats.
