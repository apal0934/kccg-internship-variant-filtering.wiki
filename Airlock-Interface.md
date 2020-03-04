# What is the Airlock Interface
The "airlock" interface is perhaps misnamed at the moment. In theory, it is to be the interface through which clinicians and researchers interact with the airlock provided by [Data61](https://data61.csiro.au). However the airlock itself is still under development and thus I have simulated a much less secure version of it with the `airlock-backend`.

In any case, the airlock interface is where clinicians and researchers can make queries on consenting genomes.

## Clinician
A clinician can search for variants on a list of genes or regions, either inputted manually, or automatically chosen based on the patient's phenotypes. They can choose from a variety of filtering options, or default to the recommended settings, run the query, and export the list of matching variants for clinical interpretation.

## Researcher
A researcher at the stage of using the interface is not authorised by a DAC to accessed actual variant data. However, they are interested in formulating a DAR, and would like to know beforehand the relevancy of the data to their research. Thus, when their query is made, aggregated graphs and statistics are returned to help guide that decision.

# How does it work?
## Clinician
Patient details are submitted, which makes a request to the [Dynamic Consent app](https://github.com/apal0934/dynamic-consent) to return the matching patient. After, a request is made to [the GeneTrustee](https://github.com/apal0934/airlock/wiki/The-GeneTrustee™) to retrieve their sample ID.

The clinician is then asked to confirm the details are correct, and then directed to the query page. Once the query details have been made, it then sends the request to the `airlock-backend` which executes the necessary calls to Vectis, VEP, etc and returns a list of filtered and annotated variants.

## Researcher
The details of the researcher and their intent are submitted, which assigns DUO codes to their request. They then input their query, and this is sent to the `airlock-backend`. The intent is sent to the Dynamic Consent app, and all patients whose consents align with the researcher's intents are then submitted to the GeneTrustee which returns their sample IDs. 

After that, exactly the same as the clinician except the variants are returned as aggregated statistics on type, pathogenicity, etc.

# Technical details
This is a simple SPA written in React using [Antd ](https://ant.design) for the styling and most components.

I also didn't make many of my own components so most of it is a mess :(

## Installation
`airlock-interface` uses npm as its package manager, and this is obtainable through installing [Node.JS](https://nodejs.org/en/). Once npm has been installed, navigate to the `airlock-interface` subdirectory and run:

`npm install`

and this will install all dependancies needed to /node_modules.

### Environment Variables
Create a `.env` file and populate it with the following:

```
REACT_APP_BACKEND_IP=[IP:PORT]
```

## Usage
In the `airlock-interface` subdirectory, simply run:

`npm start`

to start the development server at localhost:3000

### Production
To setup on a production server, compile and minify with

`npm run build`

and serve the /build folder with the server of your choice, such as `serve`:

`npm -g serve`

`serve -s build`
