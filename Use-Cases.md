# Patient
A patient can visit a GP with a medical problem that the GP identifies as potentially genetic. The patient is instructed to access/download the Dynamic Consent website/app and set up a profile, while the GP informs the patient of the genetic testing process. A sample is collected.

The creation of their profile assigns them to a GeneTrustee; there may exist one central, or multiple distributed GeneTrustees

Later when filing for the genetic test, the GP sends a request to the patient for their informed consent to continue. This triggers an alert on the patient's device, prompting their response.

On a confirmation, the sample is dispatched, assigned a sample ID, and the sample ID is returned to the GeneTrustee. This information is then stored for any future requests.

Lastly, a patient may use the Dynamic Consent app to toggle consent for their genomic data to be used on other research projects.

# Clinician
The clinician receives the sample and sequences it. This genomic data is stored in a separate genome repository. It is processed and uploaded to Variant Atlas, where it can now be accessed and interpreted through the Airlock.

The clinician can specify the patient's phenotypes, which are translated to a list of genes that are potentially affected. Then, they can choose from several options for allelic frequency, CADD, impact, etc, to filter the variants in those genes down to a list of potentially pathogenic variants.

The query is run, the variants are obtained from Variant Atlas and filtered, returned to the clinician in an exportable table.

# Researcher
Researchers who wish to make a Data Access Request (DAR) may not have prior awareness of the relevancy of the data to their research. This can be time wasting when the relevancy is little as the DAR process is time consuming.

Hence, prior to making a DAR, a researcher can access the Airlock and make a query for data that would be relevant to their research. They can specify genes/regions and filtering options, and the Airlock will execute these queries.

Researchers at this point are not authorised to access the genomic data, and thus it returns to them aggregated statistics of the variants present in their query, so they may make a more informed decision as to go ahead with the DAR, but not leak any sensitive information.