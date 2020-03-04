# What is the Airlock Backend?
The `airlock-backend` is the stand in for the Data61 airlock. It executes all (most) of the queries to services such as [Vectis](https://variantatlas.org.au) or [VEP](https://asia.ensembl.org/index.html).

It pretty much exists so patient sample data isn't passed through the browser to be looked at with F12 😋

# How does it work?

There are two main routes - researcher and clinician.

## Clinician Route
First calls `gene2variants` which does exactly what you'd expect, takes the gene names, takes a sample ID and gets all the variants for those genes for that sample.

Those genes get passed to `annotate` which also accepts filtering parameters, and annotates the variants using VEP , and then filters them according to the parameters.

These filtered and annotated variants are then returned.

## Researcher Route
First calls `consent2samples` which takes the researcher's consents and finds all samples with matching consents.
Then same process as above.

# Technical Details
## Installing
### VEP
[Install VEP](https://asia.ensembl.org/info/docs/tools/vep/script/vep_download.html#installer) to wherever you want. Make sure you install the CADD plugin, and [make sure you have the GRCh37 cache.](https://asia.ensembl.org/info/docs/tools/vep/script/vep_cache.html#pre)

#### Modifying my hardcoded mess
Change lines 63, 69, and 104 in `/airlock-backend/routes/annotate.js` to match your VEP install. 

Alternatively, add your VEP to PATH and remove line 104, but be aware the impact it could have on lines 63 and 69.

### CADD
Download the hefty `All possible SNVs of GRCh37/hg19` and `48M InDels to initiate a local setup` from [here.](https://cadd.gs.washington.edu/download)

### Dependencies
Simply run:

`npm install`

in the `airlock-backend` folder.

### Environment Variables
Create a `.env` file in the `airlock-backend` folder and populate with the following:

```
DYNAMIC_CONSENT_IP=[IP:PORT]
GENE_TRUSTEE_IP=[IP:PORT]
VEP_PATH=[PATH]
CADD_SNV_PATH=[PATH]
CADD_INDEL_PATH=[PATH]
```

## Usage
Simply run:

`npm start`

in the `airlock-backend` folder.