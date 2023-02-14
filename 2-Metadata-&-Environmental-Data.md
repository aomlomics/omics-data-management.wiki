Standards, formatting and refining, templates, etc.
## Recording metadata
Planning how and what metadata is recorded in a standardized way from the start of every project will go a long way towards saving time when submitting your data to data repositories, as well as improving overall research reproducibility. Typically, each individual sample is recorded as a row and metadata attributes for each sample are recorded in columns. The specific metadata attributes will vary depending on your 'omics method, but generally the sample metadata should contain the minimum, yet comprehensive information about the physical and chemical conditions of the sample, from collection through sequencing. A (non-comprehensive) list could include sampling environment, molecular lab procedure names, sequencing platform and model (required by NCBI SRA), and identifications for additional processing steps, e.g. sample IDs from a sequencing organization. 

Metadata should be collated from primary sources (e.g., paper notes, emails, external collaborators) and associated with sample IDs as soon as possible after it is generated. Primary sources of metadata should be backed up in case they are needed as a reference later. During this stage, the metadata should be evaluated for potential errors (e.g., incorrect GPS coordinates, missing data) and followed up on.

## Refining metadata
To refine metadata to a standard, for internal use, publication, and repository submission, you metadata should have the following characteristics:
1. Standardized: The data in each column should be written in a consistent manner, i.e. in the same format. 
2. Well defined attributes: The names of the parameters of each sample should be obvious in definition with units included if applicable.
3. Comprehensive, but not extraneous.

A general workflow of transforming and refining metadata: 
1. Fill in missing metadata: consult cruise/ship notes and other potential sources of unconsolidated information about the samples. 
2. Identify the columns that are present and compare that with those in the data dictionary, given that those are the minimum amount of information that we hope to submit with the dataset that we make publicly available.
3. Standardize the data to that of the column headers’ standards. 
4. Optional: input columns to relational database
5. Publish data to NCEI and other potential funding specific sites


## Submitting environmental data and metadata to repositories

### Metadata standards  