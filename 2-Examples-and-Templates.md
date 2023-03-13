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

## Preparation metadata templates 

Preparation metadata is directly related to the preparation of the biomaterial undergoing the 'omics assay and the process of performing the assay. A primary sample could be split (aliquoted) and processed through multiple preparation methods; therefore, there could be multiple sets of preparation metadata for a single set of samples.  

NCBI repositories (e.g., SRA, GenBank) provide some templates for the minimum required preparation metadata, while in other cases they require interactive user input. We recommend submitting your sample metadata and generating BioSample accession IDs first, although you can do both steps at the same time. **Recommend creating our own example spreadsheet for prep metadata**

**High-throughput sequencing data (SRA)**

Projects using high-throughput sequencing data (e.g., amplicon, metagenomic, RNASeq, RAD-Seq) can use the [NCBI SRA template](https://ftp-trace.ncbi.nlm.nih.gov/sra/metadata_table/SRA_metadata_acc.xlsx).

** Sanger sequencing**

Projects generated without high-throughput sequencing (e.g., single gene Sanger sequencing) can use the [NCBI Genbank template](https://submit.ncbi.nlm.nih.gov/about/bankit/).  

## Submitting processed DNA/RNA data

# Other 'omics data types

For NOAA Omics projects that generate biological data other than DNA/RNA sequencing:

* Targeted quantitative surveys (qPCR, ddPCR…)
* Proteomics
* Metabolomics  

**While these templates provide some information of formatting and support the minimum metadata required for submission to NCBI, we provide additional formatting details and recommended custom metadata fields on the [Metadata page](https://github.com/aomlomics/omics-data-management/wiki/3-Metadata-Guidelines#metadata-formats-and-custom-fields)**
