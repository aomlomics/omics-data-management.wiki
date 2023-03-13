## Metadata templates 
Genome Standards Consortium MIxS templates are the standard for sample metadata... NCBI provides a [useful link](https://submit.ncbi.nlm.nih.gov/biosample/template/) to download sample metadata templates (aka 'packages') based on your sequence data type and sample environment. These templates will be appropriate for the majority of NOAA 'Omics projects that generate DNA/RNA sequence data. A guide to choosing the right metadata package is below:  

| Metadata field | Required? | Definition | Comment |
|---|---|---|---|
| analysis type | required | The type of analysis performed | E.g., differential gene expression, transcriptome assembly, methylation profiling. ontology field - e.g. EFO, OBI or EDAM |
| computational method | required | The specific computational method or algorithm used as part of the analysis | ontology field - e.g. EFO or EDAM |
| normalization strategy | required | The approach used to normalize the data | ontology field - e.g. EFO or EDAM |
| file format | required | The file format in which the analysis is provided | ontology field - e.g. EDAM |
| file storage location | required | The location in which the data files are stored |  |
| software package | recommended | The software package used for data analysis |  |
| software version | recommended | The exact version number of the software package |  |
| analysis code | recommended | A Github link or accession number of the code used to perform the analysis  |  |
| analysis date | recommended | The date on which the analysis was performed |  |
| read index | recommended | The sequencing read a specific file represents, eg read1 or index1 |  |
| read length | recommended | The length of a sequenced read in this file, in nucleotides. |  |
| assembly type | recommended | The assembly type of the genome reference file, eg primary, complete or patch assembly. |  |
| reference genome version | recommended | The accession number of the genome reference, with version.  |  |

