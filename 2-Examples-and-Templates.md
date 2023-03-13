# DNA/RNA sequence data
## Sample metadata templates
Genome Standards Consortium MIxS templates are the standard for sample metadata, which includes information about the primary sample: when it was collected (e.g., date and time), where it was collected from (e.g., latitude, longitude, elevation/depth, site name, country, etc.), what kind of sample it was (e.g., soil, seawater, feces), and the properties of the environment during collection (e.g., temperature, salinity, pH) or experimental condition (e.g., experimental or control, disease state) from which the sample was taken. 

NCBI provides a [useful link](https://submit.ncbi.nlm.nih.gov/biosample/template/) to download sample metadata templates (aka 'packages') based on your sequence data type and sample environment. These templates will be appropriate for the majority of NOAA 'Omics projects that generate DNA/RNA sequence data, and can be used to **generate NCBI BioSamples**. A guide to choosing the right metadata package given your 'omics data type is below:  

| Data type | Description | Metadata package |
|---|---|---|
| amplicon survey | Use for any type of marker gene sequences, eg, 16S, 18S, 23S, 28S rRNA or COI obtained directly from the environment, without culturing or identification of the organisms. | MIMARKS Survey |
| metagenome | Use for environmental and metagenome sequences. | MIMS Environmental/Metagenome |
| metagenome-assembled genome | Use for metagenome-assembled genome sequences produced using computational binning tools that group sequences into individual organism genome assemblies starting from metagenomic data sets. | MIMAG Metagenome-assembled Genome |
| single amplified genome | Use for single amplified genome sequences produced by isolating individual cells, amplifying the genome of each cell using whole genome amplification, and then sequencing the amplified DNA. | MISAG Single Amplified Genome |
| uncultivated virus genome | Use for uncultivated virus genome identified in metagenome and metatranscriptome datasets. | MIUVIG Uncultivated Virus Genome |
| amplicon specimen | Use for any type of marker gene sequences, eg, 16S, 18S, 23S, 28S rRNA or COI obtained from cultured or voucher-identifiable specimens. | MIMARKS Specimen |
| cultured bacteria or archaea | Use for cultured bacterial or archaeal genomic sequences. | MIGS Cultured Bacterial/Archaeal |
| viral genome | Use for virus genomic sequences. | MIGS Viral |
| eukaryotic genome | Use for eukaryotic genomic sequences. | MIGS Eukaryotic |

For most NOAA 'Omics projects, the `water` or `sediment` environmental packages will be appropriate.

### Metadata formats and custom fields

While these templates provide some information of formatting and support the minimum metadata required for submission to NCBI, we provide additional formatting details and recommended custom metadata fields below:

| Field name | Format | Description | Custom |
|---|---|---|---|
| sample_name | {text} (restricted) | Identifies a sample and should be descriptive. It is the primary key and must be unique. Allowed characters are alphabetic [A-Za-z], numeric [0-9], and periods .. Disallowed characters include space, _, -, #, %, /, &, and *. | FALSE |
| taxid | {integer} | NCBI taxon ID for the sample. Should indicate metagenome being investigated. Examples: 410658 for soil metagenome, 749906 for gut metagenome, 412755 for marine sediment metagenome, 408172 for marine metagenome (seawater), or 449393 for freshwater metagenome. If unspecified use 408169. | TRUE |
| organism | {text} | Common name for the provided NCBI taxon ID (must match taxon_id above). Examples: soil metagenome, gut metagenome, marine sediment metagenome, marine metagenome. | FALSE |
| host_subject_id | {text} | An identifier for the ‘host’. Should be specific to a host, and can be a one-to-many relationship with samples. If this is not a host-associated study, this can be an identifier for a replicate, or can be the same as sample_name. | TRUE |
| description | {text} | Description of the sample. | TRUE |
| physical_specimen_location | {text} | Where you would go to find physical sample or DNA, regardless of whether it is still available or not. | TRUE |
| physical_specimen_remaining | {boolean} | Is there still physical sample (e.g., soil, not DNA) available? True or False. | TRUE |
| collection_date | yyyy-mm-dd hh:mm | The time of sampling, either as an instance (single point in time) or interval. In case no exact time is available, the date/time can be right truncated. Examples: 2008-01-23T19:23:10+00:00 (T optional), 2008-01-23T19:23:10 (T optional), 2008-01-23, 2008-01, and 2008; all are ISO8601 compliant except 2008-01 and 2008. Date range may also be specified: 2007-2008 or 02/2011-04/2011. | FALSE |
| latitude_deg | {decimal degrees} | Latitude where sample was collected. Postive if north of equator, negative if south of equator. Examples: 18.580 and -89.122. | TRUE |
| longitude_deg | {decimal degrees} | Longitude where sample was collected. Positive if east of prime meridian, negative if west of prime meridian. Examples: 40.743 and -10.530. | TRUE |

## Preparation metadata templates 

Preparation metadata is directly related to the preparation of the biomaterial undergoing the 'omics assay and the process of performing the assay. A primary sample could be split (aliquoted) and processed through multiple preparation methods; therefore, there could be multiple sets of preparation metadata for a single set of samples.  

NCBI repositories (e.g., SRA, GenBank) provide some templates for the minimum required preparation metadata, while in other cases they require interactive user input. We recommend submitting your sample metadata and generating BioSample accession IDs first, although you can do both steps at the same time. **Recommend creating our own example spreadsheet for prep metadata**

**High-throughput sequencing data (SRA)**

Projects using high-throughput sequencing data (e.g., amplicon, metagenomic, RNASeq, RAD-Seq) can use the [NCBI SRA template](https://ftp-trace.ncbi.nlm.nih.gov/sra/metadata_table/SRA_metadata_acc.xlsx).

** Sanger sequencing**

Projects generated without high-throughput sequencing (e.g., single gene Sanger sequencing) can use the [NCBI Genbank template](https://submit.ncbi.nlm.nih.gov/about/bankit/).  

### Metadata formats and custom fields

**Include table with 

## Useful links
[GenBank templates](https://submit.ncbi.nlm.nih.gov/templates/)
[Where to submit different NCBI data types](https://www.ncbi.nlm.nih.gov/genbank/submit_types/)
[NIH tool to format all types of metadata](https://metagenote.niaid.nih.gov/)