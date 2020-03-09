# What is the GeneTrustee?
The GeneTrustee is a framework for the secure storage of bio-samples, devised by Professor Burnett in his 2003 paper.

Essentially, it is a three party consent system in which patient information (first party) is separated from the sample (second party) and the only link between the two is held by the third party (the GeneTrustee).

Currently, this has been implemented on paper. However, a modern version requires databases.

# How does it work?
In this proof of concept, it is three databases, one for each party:
1. The patient information database within [the Dynamic Consent prototype](https://github.com/apal0934/dynamic-consent)
2. The genetic samples within [Vectis](https://variantatlas.org.au), and
3. The GeneTrustee with the link between the two in this repo

Essentially, the GeneTrustee is a join table of user IDs and sample IDs as in this diagram:

![](https://lh5.googleusercontent.com/w0xb7Xxv8tlFCdlmLN7F7ijeYduEcL60DCIhj1WSqnghM6ulK2DMEh7Aa2agEsrb72eaJMYR6Y1Yh-cXvJUN10dEb4ifg52aLu9MObSxoeTPoi4MzbI=w1280)

# Technical details
This proof of concept implements the GeneTrustee using the FastAPI framework for Python 3.6+ and MongoDB. Instead of a RESTful API, it uses GraphQL because I wanted to learn something new :)

I didn't give much foresight into the names of things so bear with me.

## Models
### Mapping
The Mapping model (or Mongo document) is simply a userID and a sampleID (I think I called it genomeID). Each instance is referred to as a Mapping because its intention is to map the userID to the sampleID.

The userID comes from the Dynamic Consent app and is an INT, the sampleID comes from Vectis and is a STRING.

## Mutations
### Create Mutation
The only mutation as others, such as deletion or editing, weren't required for the prototype.

Takes a userID and a sampleID and creates a Mapping instance.

## Queries
### User -> Genome
Takes in a userID, returns the Mapping instance associated with it (and thus the sampleID)

### Users -> Genomes
Takes in a list of userIDs and returns a list of Mapping instances

## Installation
Due to its platform agnostic dependencies, this will run on Windows/MacOS/Linux and all three have been tested.
### MongoDB
Since this uses MongoDB for its databasing, please refer to the MongoDB [documentation](https://docs.mongodb.com/manual/installation/) to install it for your particular system.

### GeneTrustee
The project virtual environment is managed with [pipenv](https://pipenv-fork.readthedocs.io/en/latest/). Any sufficiently modern (3.5+) version of Python should work, but it will complain if you are not using Python 3.7.

Once you have installed pipenv, navigate to the root of the repo and run:

`pipenv shell`

This will create the virtual environment using the Pipfile. Once it has been successfully created, either run:

`pipenv install`

or

`pipenv install --dev`

depending on if you wish to just run the prototype, or wish to develop it further. The development packages are simply linters and formatters and not strictly necessary.

## Usage
This is simply a database with an API layer and comes with a `uvicorn` server, so all that needs to be done is:
1. Make sure your instance of MongoDB is running, and
2. Run `uvicorn gene_trustee.main:app --port [PORT]` from the root of the repo.
3. Navigate to localhost:[PORT] and add a mapping between a patient ID and a user ID like so:

```gql
mutation {
	createMapping(userId: [USER_ID], genomeId: "[GENOME_ID]") {
    mapping {
      userId
    }
  }
}
```
