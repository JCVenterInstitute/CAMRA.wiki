
<p align="center">
  <img height="175" src="Images/camra-blue-logo.png">
</p>

# Example Usage of the hAMRinization pipeline 



## Table of Contents
- [Introduction](#introduction)
- [Usage](#usage)
- [License](#license)

## Introduction

### About the Examples
This example shows both local and Terra based runs using the example sequence and additional information. The sequence is a <i> Escherichia coli </i> genome from cAMERah derived from [NCBI](https://www.ncbi.nlm.nih.gov/biosample/SAMN45204645/). The local runs uses the hAMRiniztion image built using the Dockerfile in the [github](https://github.com/JCVenterInstitute/CAMRA/blob/main/Dockerfiles/HAMRONIZATION/hAMRonization.Dockerfile). It can also be pulled from [DockerHub](https://hub.docker.com/repository/docker/thclarke/harmonization)

## Usage
### Terra.bio

Below is the workflow to create and run the example data on Terra from signing up to running the complete AMR analysis. 

#### Setup

First, to run sign in or sign-up for terra
![Signup](https://github.com/JCVenterInstitute/CAMRA/blob/tclarke/examples/Images/camra-terra-signup.png)

Select Project and workspace:
![Select](https://github.com/JCVenterInstitute/CAMRA/blob/tclarke/examples/Images/camra-terra-workspace-select.png)

#### Upload data
First upload the test assembly and then the metadata in table (see below):

![Upload](https://github.com/JCVenterInstitute/CAMRA/blob/tclarke/examples/Images/camra-terra-upload-data.png)

You can create a new table with the data (below):

entity:test_id | Assembly | Organism | Genus | Species
-- | -- | -- | -- | --
SAMN45204645 | GCF_048590205.1_ASM4859020v1_genomic.fasta.gz | Escherichia coli | Escherichia | coli 

#### Running hARMinizor

The WDL from the [git](https://github.com/JCVenterInstitute/CAMRA/blob/tclarke/examples/Workflows/CAMRA_AMR_WF.wdl) is in dockstore. It can be found by searching WDLs for CAMRA and selecting CAMRA-AMR_Detection-WDL:

![Dockstore-search](https://github.com/JCVenterInstitute/CAMRA/blob/tclarke/examples/Images/camra-dockstore-search.png)

You should then upload the WDL from dockstore to Terra:

![Dockstore-search](https://github.com/JCVenterInstitute/CAMRA/blob/tclarke/examples/Images/camra-dockstore-wdl.png)

The WDL is then in Terra Workflows: 

![Workflow](https://github.com/JCVenterInstitute/CAMRA/blob/tclarke/examples/Images/camra-terra-workflows.png)

It can be selected and run using the variables in the table:

![Run_Wdl](https://github.com/JCVenterInstitute/CAMRA/blob/tclarke/examples/Images/camra-terra-run-wdl-variables.png)

Multiple AMR programs will be run and then combined using the hARmonizer. The results are in the table and can be downloaded. These results can be compared to the final files in the git] including [HARMONIZED_TERMS.tsv](https://github.com/JCVenterInstitute/CAMRA/tree/tclarke/examples/examples/HARMONIZED_TERMS.tsv) and [CONSOLIDATED_TERMS.tsv](https://github.com/JCVenterInstitute/CAMRA/tree/tclarke/examples/examples/CONSOLIDATED_TERMS.tsv)

### Local Run 
- uses [Docker](https://www.docker.com/products/docker-desktop/) as a container for the different AMR programs. Docker is required to run on
- can use [Cromwell](https://github.com/broadinstitute/cromwell/releases/tag/91)  from the Broad Institute as a wrapper to run the hAMRinzator, and the 

A description using example [input data](https://github.com/JCVenterInstitute/CAMRA/tree/tclarke/examples/examples/Initial) including a cAMRAh fasta assembly and a JSON file.

#### Cromwell Run

Example using the full [AMR workflow](h)
 - Download the latest [cromwell jar file](https://github.com/broadinstitute/cromwell/releases/tag/91))
 - Set up a directory to run crowmell
 - Download the CARD databases and unzip the files using bunzip2:
	 A. Homolog and Variance data (https://card.mcmaster.ca/download/6/prevalence-v4.0.2.tar.bz2)
	 - nucleotide_fasta_protein_variant_model_variants.fasta
	 - protein_fasta_protein_variant_model_variants.fasta
	 - nucleotide_fasta_protein_homolog_model_variants.fasta
	 - protein_fasta_protein_homolog_model_variants.fasta

	B.  ARO database (https://card.mcmaster.ca/download/5/ontology-v4.0.1.tar.bz2)	
	- aro.obo
 - Download the [JSON](https://github.com/JCVenterInstitute/CAMRA/tree/tclarke/examples/examples/Initial/harm-SAMN45204645.json) and [FASTA](https://github.com/JCVenterInstitute/CAMRA/tree/tclarke/examples/examples/Initial/GCF_048590205.1_ASM4859020v1_genomic.fna.gz) files from the git
    - edit the JSON to add your BV-BRC username and password
 - Run Cromwell using the workflow from Git and the example json file

> java -jar cromwell-90.jar run WORKFLOW.wdl -i harm-SAMN45204645.json

### Output
The results are two files: HARMONIZED_TERMS.tsv and CONSOLIDATED_TERMS.tsv
#### CONSOLIDATED_TERMS.tsv

 The CONSOLATED terms are in tabular format, with each gene locus as a row. This file is a summary of the Harmonized file. The columns of the table have information showing:

 - each genomic locus including the starting base pair and the stopping  base pair and  the contig from which it derives (columns 1-3). 
  - The evidence for the locus being AMR, including whether from one or multiple files (column 4), the number of matches (column 5), and the matches with a matching or similar name (column 6)
   - The results from blastx match to the locus including the percent identity of the match (column 7), the gene name from the match (column 8), where the match decerives from (column 9), and the reference number of the match (column 10). In cases where the match was to the CARD db, an Antibiotic Restiance (ARO) term is given.
   - Additional CARD information when the locus maps to a CARD gene, including the type of resistance given by the gene (column 11), fuller information on the definiation (column 12), any parental ARO terms (column 13), and any homologous terms (column 15).

| start | stop  | contig               | match_type    | hits | agreeing_hits | pident | gene_name               | database | ref_accession            | name_space            | definition                                                                                                                                                                                                                                                                                                                                                                                        |
|-------|-------|----------------------|---------------|------|---------------|--------|-------------------------|----------|--------------------------|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 2     | 775   | NZ_JBMAZT010000086.1 | Multiple hits | 5    | 4             | 100    | Detection_Model:Protein | CARD     | ARO:3004089              | antibiotic_resistance | "ANT(3'')-IIa is a aminoglycoside nucleotidyltransferase identified in Acinetobacter spp. via horizontal gene transfer mechanisms." [PMID:28152054]                                                                                                                                                                                                                                               |
| 69    | 593   | NZ_JBMAZT010000041.1 | Multiple hits | 4    | 4             | 100    | Detection_Model:Protein | CARD     | ARO:3002895              | antibiotic_resistance | "SAT-2 is a plasmid-mediated streptothricin acetyltransferase, which confers resistance to streptothricin, a nucleoside antibiotic. Originally described from an E. coli plasmid sequence by Heim et al., 1989." [PMID:2157196, PMID:2550905]                                                                                                                                                     |
| 2243  | 3043  | NZ_JBMAZT010000046.1 | Multiple hits | 5    | 5             | 100    | aph(3'')-Ib             | CARD     | ARO:3002639              | antibiotic_resistance | "APH(3'')-Ib is an aminoglycoside phosphotransferase encoded by plasmids, transposons, integrative conjugative elements and chromosomes in Enterobacteriaceae and Pseudomonas spp." [PMID:2653965]                                                                                                                                                                                                |
| 3046  | 3882  | NZ_JBMAZT010000046.1 | Multiple hits | 5    | 5             | 100    | Detection_Model:Protein | CARD     | ARO:3002660              | antibiotic_resistance | "APH(6)-Id is an aminoglycoside phosphotransferase encoded by plasmids, integrative conjugative elements and chromosomal genomic islands in K. pneumoniae, Salmonella spp., E. coli, Shigella flexneri, Providencia alcalifaciens, Pseudomonas spp., V. cholerae, Edwardsiella tarda, Pasteurella multocida and Aeromonas bestiarum." [PMID:2653965, PMID:18413319, PMID:19465049, PMID:15722395] |
| 85554 | 86858 | NZ_JBMAZT010000005.1 | Single Hit    | 1    | 1             | 98.16  | (Bla)AmpC1_Ecoli        | argannot | FN649414:2765051-2766355 |                       |                                                                                                                                                                                                                                                                                                                                                                                                   |


#### HARMONIZED_TERMS.tsv

 The HARMONIZED terms are in tabular format, with each gene locus from each AMR program as a row. Thus is is possible for a locus to be represented multiple times. The columns of the table have information showing:

 - each genomic locus including the starting base pair and the stopping  base pair and  the contig from which it derives (columns 10-12). These are all collected as a loci group (column 1) which form the rows in the CONSOLODATED_TERMS.tsv
  - The evidence for the locus being AMR, including whether the program from which it was found and match in an array format (column 2), the gene name from the match (column 3) and the percent match (co
   - The results from blastx match to the locus including the percent identity of the match (column 7), the gene name from the match (column 8), where the match decerives from (column 9), and the reference number of the match (column 10). In cases where the match was to the CARD db, an Antibiotic Restiance (ARO) term is given.
   - Additional CARD information when the locus maps to a CARD gene, including the type of resistance given by the gene (column 11), fuller information on the definiation (column 12), any parental ARO terms (column 13), and any homologous terms (column 15).
