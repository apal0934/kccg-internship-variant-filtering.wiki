# patient2sample.js
## Overview
patient2sample takes in a patient's first name, last name, and date of birth, and returns their sample ID from the GeneTrustee

## Input 
```json
{
    "firstName": "str",
    "lastName": "str",
    "dateOfBirth": "(int) the getTime() of a JS date object"
}
```

## Description 
1. Makes a request to the Dynamic Consent database for the user with that first name, last name, DoB combo
2. Makes a request to the GeneTrustee for that user's sample ID
3. Returns the sample ID

Side note this function, for whatever reason (read: me), is not async at all.