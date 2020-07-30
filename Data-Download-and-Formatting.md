# Data download

Data can be downloaded one at a time using NCBI FTP, Ensembl, FungiDB etc. For example if you want to download the available Sclerotinia genomes you can go to NCBI Genomes [and search](https://www.ncbi.nlm.nih.gov/genome/?term=Sclerotinia). 
![Sclerotinia Genome Search Page Result at NCBI](https://stajichlab.github.io/coding/Data_access/img/Sclerotinia_Genomes_Search.png)

Clicking on the Sclerotinia sclerotia link takes you to the [NCBI genome page](https://www.ncbi.nlm.nih.gov/genome/487) for this species. 

Then you can navigate to the [RefSeq](https://ftp.ncbi.nlm.nih.gov/genomes/refseq/fungi/Sclerotinia_sclerotiorum/latest_assembly_versions/GCF_000146945.2_ASM14694v2/) links for [protein](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/146/945/GCF_000146945.2_ASM14694v2/GCF_000146945.2_ASM14694v2_protein.faa.gz) or genome, or the [genome assembly](https://www.ncbi.nlm.nih.gov/genome/487?genome_assembly_id=325411) page to get access to the data.

One link that is helpful for researchers looking to do orthology analysis or use the proteins in further study is the protein links. I download the `_translated_cds.faa.gz` file for my analyses because the gene LOCUS information is encoded in the FastA header as `[locus_tag=NAME]`. 

![Sclerotinia sclerotium RefSeq file listings page](https://stajichlab.github.io/coding/Data_access/img/Sclerotinia_sclerotium_RefSeq.png)

To download this protein file on the command line I use `curl` or `wget` like this:
```
curl -O https://ftp.ncbi.nlm.nih.gov/genomes/refseq/fungi/Sclerotinia_sclerotiorum/latest_assembly_versions/GCF_000146945.2_ASM14694v2/GCF_000146945.2_ASM14694v2_translated_cds.faa.gz
# or
wget https://ftp.ncbi.nlm.nih.gov/genomes/refseq/fungi/Sclerotinia_sclerotiorum/latest_assembly_versions/GCF_000146945.2_ASM14694v2/GCF_000146945.2_ASM14694v2_translated_cds.faa.gz
```

# Data Reformatting

## Sequence Identifiers

Sometime it is preferable to use the shorter LOCUS_NUMBER format for protein/gene identifiers than NCBI protein accessions.
Let's say you want to do an OrthoFinder for genomes annotated in genbank - sequence IDs look like this

```
>lcl|NW_001843701.1_prot_XP_001695286.1_4 [locus_tag=CHLREDRAFT_111160] [db_xref=GeneID:5720861] [protein=predicted protein] [partial=5'] [protein_id=XP_001695286.1] [location=complement(join(65..229,347..408,637..>712))] [gbkey=CDS]
```
But you want them to look like this
```>CHLREDRAFT_181801 lcl|NW_001843710.1_prot_XP_001695761.1_1 ...```
Here's a one line Perl that will fix them. 
1. Download a genome annotation protein set - use the _translated_cds.faa.gz file instead of proteins.faa
```curl -O  https://ftp.ncbi.nlm.nih.gov/genomes/refseq/plant/Chlamydomonas_reinhardtii/latest_assembly_versions/GCF_000002595.1_v3.0/GCF_000002595.1_v3.0_translated_cds.faa.gz
gunzip *_cds.faa.gz```
2. Convert the Identifiers by using perl regular expressions to match `lcl|NW_001843701.1_prot_XP_001695286.1_4` and `CHLREDRAFT_111160` and move their order around
```perl -i.bak -p -e 's/^>(\S+)\s+(.*)\[locus_tag=([^\]]+)\]/>$3 $1 $2/' *_cds.faa``` 
This would process all files in the folder like this so you could operate on many hundreds if you need to

Note that this pattern - the second set of parens (.*) takes into account the fact that two different order of locus tag are found in the files - see the two types the [gene=HIS2] is found

```>lcl|NW_001843687.1_prot_XP_001694838.1_10 [gene=HIS2] [locus_tag=CHLREDRAFT_931]
>lcl|NW_001843710.1_prot_XP_001695761.1_1 [locus_tag=CHLREDRAFT_181801] [db_xref=GeneID:5721334]```
