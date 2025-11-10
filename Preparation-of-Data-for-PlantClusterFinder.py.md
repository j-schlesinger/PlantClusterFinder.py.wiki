# Data Preparation
PlantClusterFinder.py relies on several input files to determine enzyme function and plant genome metadata.
## Universal Inputs
The `ReactionMetabolicDomainClassification.txt` and `scaffold-tailoring-reactions-05082016.tab` are input files describing the metadata about reactions that might be seen in the species-specific database. Example files in the Inputs/ folder can be used, but will not contain reactions described after 2015.
## Organism Inputs
The following genomic information is required:
- genome in hardmasked FASTA format (from assembled genome)
- protein sequences  (from annotated genome)
- gene location data (from annotated genome)
- mapping between gene names in annotation and protein names in FASTA
- PGDB data (output from [Pathway Tools](https://www.pathwaytools.com/))
### Genome FASTA data
Each chromosome/scaffold should be presented in order with any sequencing gaps replaced with 'N'. The description line will be used to name the chromosome/scaffold in the output.
### Protein Sequences
A representative protein sequence for each protein-producing gene should be represented in this FASTA file. The description will be used as the identifier to link proteins to genes in the mapping file.
### Gene Location Data 
A tab separated file with the following columns:
1. Gene Name: name of the gene to be mapped to proteins
2. Gene Start (bp): Start location of the gene
3. Gene End (bp): End location of the gene
4. Chromosome Name: chromosome or scaffold where the gene is found
5. Strand: 1 or -1 to indicate if gene is on the + or - strand.
### Mapping between gene names and protein names
A tab separated file with the following columns:
1. Gene Name (from Gene Location Data)
2. Transcript Name: identifier from protein FASTA
3. Protein Name: identical to Transcript Name
### PGDB Data Output
From Pathway Tools, the following flat file outputs are required.
- genes.dat
- proteins.dat
- enzrxns.dat
- reactions.dat


### Mapping between 