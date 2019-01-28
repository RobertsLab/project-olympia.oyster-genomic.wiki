#### Sample collection was performed by members of [the Roberts Lab.]( http://robertslab.info)

#### RNA extractions
- Ctenidia, mantle, and adductor performed by [Katherine Silliman](https://benchling.com/s/etr-5HBBfmBYAvQbzdrHjc61). Gonad extractions by Sam White.

#### RNA-Seq library prep and sequencing was performed by [UChicago Functional Genomics Core](https://fgf.uchicago.edu/)
---
##### Sequencing Details
- RNA-Seq library prep and sequencing
- 11 directional RNA-Seq libraries
- 2 lanes PE100bp, HiSeq4000

##### Notebook:
- [Katherine's Benchling](https://benchling.com/s/etr-5HBBfmBYAvQbzdrHjc61)

##### Samples: 
- 14 individual adult <em>Ostrea lurida</em>
- 10 from acidification stress experiment by K. Silliman
  * CA1A_6A (San Francisco, ambient pH, adductor muscle)
  * CA1A_6C (San Francisco, ambient pH, ctenidia)
  * CA1A_6M (San Francisco, ambient pH, mantle)
  * BC1A_9C (Ladysmith Harbour, BC, ambient pH, ctenidia)
  * OR1A_1C (Coos Bay, OR, ambient pH, ctenidia)
  * CA1B_14A (San Francisco, low pH, adductor)
  * CA1B_14C (San Francisco, low pH, ctenidia)
  * CA1B_14M (San Francisco, low pH, mantle)
  * BC1B_16C (Ladysmith Harbour, BC, low pH, ctenidia)
  * OR1B_24C (Coos BAy, OR, low pH, ctenidia)
- 4 gonad samples from acidification experiment by Laura Spencer (?)
  * NF_28_MA
  * SN_31_FA
  * SN_20_ML
  * NF_23_FL

##### Sample collection date(s) and personnel:
- Roberts Lab, Sept. 2016

##### DNA extraction date(s), tissue(s), method(s), and personnel:
- [20171111, mantle/ctenidia/adductor, PureLink RNA Mini Kit w/ Trizol , Katherine](https://benchling.com/s/prt-mv0aflcDS9mvzpCpprHA)
- [20170720, gonad,  PAXgene Tissue RNA Kit, Sam](https://robertslab.github.io/sams-notebook/2017/07/20/rna-isolation-olympia-oyster-gonad-tissue-in-paraffin-histology-blocks-2.html)

##### Sample submission date(s):
- 20171207

##### QC Report(s) and brief summaries:

##### Data receipt date(s), format(s), description, and storage location:
###### Data: FASTQ sequencing files

Received: 20180201

Format: FASTQ (Illumina HiSeq4000)

Location: http://owl.fish.washington.edu/nightingales/O_lurida/

Files:  

| Filename  | Sample Name  | Reads  |
|-----------|--------------|--------| 
| CP-1_S1_L004_[R1,R2]_0343.fastq.gz | CA1B_14A | 36,798,673 | 
| CP-1_S1_L004_[R1,R2]_0348.fastq.gz | CA1B_14A |26,823,525 | 
| CP-2_S2_L004_[R1,R2]_0343.fastq.gz | OR1A_1C | 26,618,821 | 
| CP-2_S2_L004_[R1,R2]_0348.fastq.gz | OR1A_1C | 34,924,054| 
| CP-3_S3_L004_[R1,R2]_0343.fastq.gz | BC1A_9C | 30,673,541| 
| CP-3_S3_L004_[R1,R2]_0348.fastq.gz | BC1A_9C | 31,251,073| 
| CP-4_S4_L004_[R1,R2]_0343.fastq.gz | CA1A_6M | 32,280,486| 
| CP-4_S4_L004_[R1,R2]_0348.fastq.gz | CA1A_6M | 28,715,554| 
| CP-4Spl_S11_L004_[R1,R2]_0343.fastq.gz | SN-20,SN-31,NF-23,NF-28 | 29,622,165 | 
| CP-4Spl_S11_L004_[R1,R2]_0348.fastq.gz | SN-20,SN-31,NF-23,NF-28 |32,804,436| 
| CP-5_S5_L004_[R1,R2]_0343.fastq.gz | CA1A_6C |28,482,251 | 
| CP-5_S5_L004_[R1,R2]_0348.fastq.gz | CA1A_6C | 33,335,677| 
| CP-6_S6_L004_[R1,R2]_0343.fastq.gz | CA1A_6A |28,546,638 | 
| CP-6_S6_L004_[R1,R2]_0348.fastq.gz | CA1A_6A |34,570,741 | 
| CP-15_S7_L004_[R1,R2]_0343.fastq.gz | OR1B_24C | 32,688,003| 
| CP-15_S7_L004_[R1,R2]_0348.fastq.gz | OR1B_24C | 31,371,982| 
| CP-16_S8_L004_[R1,R2]_0343.fastq.gz | BC1B_16C | 32,186,608| 
| CP-16_S8_L004_[R1,R2]_0348.fastq.gz | BC1B_16C | 29,914,858| 
| CP-17_S9_L004_[R1,R2]_0343.fastq.gz | CA1B_14M |34,099,923 | 
| CP-17_S9_L004_[R1,R2]_0348.fastq.gz | CA1B_14M |29,990,849| 
| CP-18_S10_L004_[R1,R2]_0343.fastq.gz | CA1B_14C |35,579,204 | 
| CP-18_S10_L004_[R1,R2]_0348.fastq.gz | CA1B_14C | 28,795,458|

## Transcriptome Assemblies

### Trinity and OrthoFinder Assembly  

Location: http://owl.fish.washington.edu/wetgenes/201811_RNASeq_AssemblyV1/

Reads from each population (CA, OR, BC, WA) were assembled separately using Trinity v.2.8.4 (pooled across tissue types). The assemblies from CA,, OR, and BC were then compared using [OrthoFinder](https://github.com/davidemms/OrthoFinder) to generate Orthogroups across populations. Only Orthogroups found in all three populations were retained. All the transcripts found in these retained Orthogroups were combined into a [fasta file](http://owl.fish.washington.edu/wetgenes/201811_RNASeq_AssemblyV1/OL-orthoLongV1-CABCOR.fasta), and a [tab-separated file](http://owl.fish.washington.edu/wetgenes/201811_RNASeq_AssemblyV1/OL-orthoLongV1-CABCOR.trans_gene_map) lists the relationship between transcript and Orthogroup. Orthogroups can be considered distinct genes for analyses.

Files:  

| Filename  | Description  | Seq files included |
|-----------|--------------| --------------- |
| OL-orthoLongV1-CABCOR.fasta | Transcripts belonging to conserved Orthogroups across all 3 populations |  NA |
| OL-orthoLongV1-CABCOR.trans_gene_map | tab-separated file with transcript name and Orthogroup | NA |
| Oyster_gon_Trinity.fasta | Trinity assembly of gonad samples from Puget Sound | CP-4Spl_S11 |
| Oyster_CA_Trinity.fasta | Trinity assembly of ctenidia, adductor, and mantle samples from San Francisco, CA |  CP-1_S1, CP-4_S4, CP-5_S5, CP-6_S6, CP-17_S9, CP-18_S10 | 
| Oyster_BC_Trinity.fasta | Trinity assembly of gonad samples from Ladysmith Harbor, BC | CP-3_S3, CP-16_S8 |
| Oyster_OR_Trinity.fasta | Trinity assembly of gonad samples from Coos Bay, OR | CP-2_S2, CP-15_S7  |