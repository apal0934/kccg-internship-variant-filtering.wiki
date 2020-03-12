# consent2samples.js
## Overview
In the Dynamic Consent app, a user toggles on and off their consent to a variety of options, and this is stored in the Dynamic Consent database.

When a researcher is wanting to make their query, they know not the samples beforehand on which they wish to query. This function matches their intentions to any user who consents to the same options.

Example:

User A consents to: NFP for GRU

User B consents to: NFP & Commercial for HMB

If a NFP requests for GRU, it will match them to User A and User B. If a commercial company requests for GRU, it will only match them to User B.

## Input 
I'm not sure if you can call this outside of `researcher.js` but the input is just a JSON object "consentData" which has within:

* "consentOrgs"
    * An integer value representing the organisation type making the request (something like 0 for NFP, 1 for Uni/Research, etc)
* "consentPurpose"
    * A str array of DUO codes representing the purpose (GRU, HMB, etc)
* "consentHpos"
   * A str array that is only required if using DS-XX of HPO terms representing disease (should be OMIM)

## Description
1. Makes a request to the Dynamic Consent database for any user IDs matching the consentData
2. Makes a request to the GeneTrustee for those users' sample IDs
3. Returns the sample IDs

