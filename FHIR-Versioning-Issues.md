# FHIR Versioning Issues

### Target Vendor FHIR Support

| Endpoint | DSTU2 | STU3 |
| -------- | ----- | ---- |
| SMART Sandbox | :heavy_check_mark: | :heavy_check_mark: |
| Cerner | :heavy_check_mark: | :x: |
| Epic | :heavy_check_mark: | |
| Allscripts | :heavy_check_mark: | :heavy_check_mark: |
| BlueButton 2.0 |  | :heavy_check_mark: |
|   |   |
|   |   |
|HSPC Sandboxes | :heavy_check_mark: | :heavy_check_mark: |


### Issues

**Merging & deconfliction**: data needs to be in the same format in order for the generic matcher and deconflictor to be able to handle it. Using similar but different formats like FHIR DSTU and STU3 could result in an identical concept being represented similarly but not exactly identically across providers (ex, a patient's diagnosis of Diabetes), or it could result in duplicates as the matcher would not consider them equivalent and would add both to the curated record (ex, a MedicationOrder in DSTU2 as opposed to a MedicationRequest in STU3).

**Display**: separate display code will be necessary for each output format that is supported.

**FHIR Server**: part of the goal of the HDM is to provide a single FHIR endpoint to access all of a patient's aggregated and curated data.  


### Options
 - Restrict ourselves to only 1 version of FHIR
 - Convert all incoming data to our own internal format
 - Convert all incoming data into a consistent version of FHIR


### Details

#### Restrict ourselves to only 1 version of FHIR
For the HDM MVP, there are enough vendors using either format that we could provide a compelling demo restricted to only one version of FHIR. We would use that version of FHIR throughout and ignore any other versions. This is the "kick the can down the road" option.

#### Convert all incoming data to our own internal format

Upside:
 - Consistency between data elements from various sources
 - Data model only includes the data elements we actually use
 - Don't need to migrate every time there's a new FHIR release -- just create a new output-converter

Downside:
- Significant effort; need to define a new standard for all data types
- likely isn't going to be all that different from FHIR anyway
- possibility of introducing mapping errors
- Is it worth it at this stage?

#### Convert all incoming data to FHIR DSTU2
Because more of our targeted vendors support DSTU2 than STU3, one option is to use DSTU2 everywhere internally and expose the data as DSTU2. 

Downsides:
 - mappings from STU3 to DSTU2 are less likely to be consistent
 - new fields may have been added in STU3 that cannot be represented in DSTU2

#### Convert all incoming data to FHIR STU3


### Recommendation

#### Convert all incoming data to FHIR STU3

Because STU3 is the most current release of FHIR, conceptually it makes the most sense to upgrade the older resources to the newer standard.
