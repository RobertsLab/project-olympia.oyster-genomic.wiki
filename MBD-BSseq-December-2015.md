### Progress of high-throughput sequencing, and analysis, of Olympia oyster (<em>Ostrea lurida</em>), MBD-enriched and bisulfite-treated DNA from two parent populations, both grown out in Clam Bay (Manchester):

- Hood Canal (HC)
- Oyster Bay (SS/South Sound)

---
##### Notebook(s):
- [Sam's Notebook](http://onsnetwork.org/kubu4/category/olympia-oyster-reciprocal-transplant/mbd-enrichment-for-sequencing-at-zymoresearch/)

##### Sample collection and DNA preparations:
- Katherine Silliman


##### Sample collection date(s) and personnel:
- Summer 2015, Katherine Silliman.

##### Sample(s):
Presumably adult oyster samples (also referred to as F1s) that she used for spawning during Summmer 2015.

| Sample  | Weight (grams in shell)| Length (mm) | Raw 2bRAD reads |
|---------|------------------------|-------------|-----------------|
| hc1_2B  | 2.2                    |  17.41      | 1521
| hc1_4B  | 1.9                    |  20.43           | 2294290
| hc2_15B | 2.2                    |  25.33      | 2498
| hc2_17  | 1.1                    |  19.38      | (seq 4x)best = 2964986
| hc3_1   | 2.2                    |  26.79        | 1863108
| hc3_5   | 1.9                    |  19.5       | 1915
| hc3_7   | 1.4                    | 18.43            | 2438612
| hc3_10  | 1.2                    |  19.80           | 4091281
| hc3_11  | 2.1                    |   20.54          | 2901608
| ss2_9B  | 1.5                    | 17.2        | 749
| ss2_14B | 2.2                    | 21.02       | 29745
| ss2_18B | 5.3                    | 35.76       | 3016
| ss3_3B  | 2.1                    | 22.71       | 2076769
| ss3_14B | 2.4                    | 24.71       | 2661152
| ss3_15B | 2.6                    | 26.78       | 2816364
| ss3_16B | 4.2                    | 39.57       | 2070520
| ss3_20  | 2.3                    | 26.96       | 1656456
| ss5_18  | 5.4                    | 27.34       | 2358172


##### DNA preparation date(s), tissue(s), method(s), and/or personnel:
- Dissection, adductor muscle, Katherine Silliman
- [20151030](http://wp.me/p4PESb-6H), [20151029](https://marinegenes.com/2015/10/29/102915/), [20151026](https://marinegenes.com/2015/10/26/monday-102615/), [20151027](https://marinegenes.com/2015/10/27/tuesday-102715/), DNA extractions using Omega E.Z.N.A. Mollusc DNA Kit, Katherine Silliman
- [20151120, DNA sonication, Sam](https://robertslab.github.io/sams-notebook/2015/11/20/dna-sonication-oly-gdna-for-mbd.html)
- [20151122, MBD enrichment, MethylMiner Kit, Sam](https://robertslab.github.io/sams-notebook/2015/11/22/mbd-enrichment-sonicated-olympia-oyster-gdna.html)

#### Sequencing Details

##### Sequencing: ZymoResearch.

- Bisulfite conversion, multiplex library construction

- Sequencing Platform: Illumina HiSeq2500

- Number of libraries: 1

- Number of sequencing lanes: 3

- Read Type/Length: 50bp single-end, single index

##### Sample submission date(s):
- [20151208](http://onsnetwork.org/kubu4/2015/12/08/sample-submission-olympia-oyster-mbd-enriched-dna-to-zymoresearch/)

##### QC Report(s) and brief summaries:

- Zymo was disappointed with initial sequencing run; repeated sequencing.

##### Data receipt date(s), format(s), description, and storage location:

- Received: 20160108

- Total Number of Files: 108

- Format: FASTQ (Illumina HiSeq2500)

- Location: http://owl.fish.washington.edu/nightingales/O_lurida/20160203_mbdseq/

Files:

Notes about files
> The 18 samples listed above had previously been MBD-enriched and then sent to ZymoResearch for bisulfite conversion, multiplex library construction, and subsequent sequencing. The library (multiplex of all samples) was sequenced in a single lane, three times. Thus, we would expect 54 FASTQ files. However, ZymoResearch was dissatisfied with the QC of the initial sequencing run (completed on 20160129), so they re-ran the samples (completed on 20160202). This created two sets of data, resulting in a total of 108 FASTQ files.

> Filenames containing s1, s2, or s3 are from initial sequencing run.

> Filenames containing s4, s5, or s6 are from second sequencing run.

| FILENAME                 | READS    | SAMPLE  |
|--------------------------|----------|---------|
| zr1394_10_s1_R1.fastq.gz | 12129726 | ss2_9B  |
| zr1394_10_s2_R1.fastq.gz | 11482874 | ss2_9B  |
| zr1394_10_s3_R1.fastq.gz | 10547199 | ss2_9B  |
| zr1394_10_s4_R1.fastq.gz | 26306980 | ss2_9B  |
| zr1394_10_s5_R1.fastq.gz | 26573036 | ss2_9B  |
| zr1394_10_s6_R1.fastq.gz | 26384567 | ss2_9B  |
| zr1394_11_s1_R1.fastq.gz | 7893266  | ss2_14B |
| zr1394_11_s2_R1.fastq.gz | 7495554  | ss2_14B |
| zr1394_11_s3_R1.fastq.gz | 6775729  | ss2_14B |
| zr1394_11_s4_R1.fastq.gz | 18477911 | ss2_14B |
| zr1394_11_s5_R1.fastq.gz | 18305906 | ss2_14B |
| zr1394_11_s6_R1.fastq.gz | 18325711 | ss2_14B |
| zr1394_12_s1_R1.fastq.gz | 9669005  | ss2_18B |
| zr1394_12_s2_R1.fastq.gz | 9147875  | ss2_18B |
| zr1394_12_s3_R1.fastq.gz | 8338418  | ss2_18B |
| zr1394_12_s4_R1.fastq.gz | 20188420 | ss2_18B |
| zr1394_12_s5_R1.fastq.gz | 20006134 | ss2_18B |
| zr1394_12_s6_R1.fastq.gz | 19958692 | ss2_18B |
| zr1394_13_s1_R1.fastq.gz | 9840016  | ss3_3B  |
| zr1394_13_s2_R1.fastq.gz | 9358447  | ss3_3B  |
| zr1394_13_s3_R1.fastq.gz | 8578615  | ss3_3B  |
| zr1394_13_s4_R1.fastq.gz | 21598254 | ss3_3B  |
| zr1394_13_s5_R1.fastq.gz | 21823361 | ss3_3B  |
| zr1394_13_s6_R1.fastq.gz | 21660067 | ss3_3B  |
| zr1394_14_s1_R1.fastq.gz | 13367447 | ss3_14B |
| zr1394_14_s2_R1.fastq.gz | 12782967 | ss3_14B |
| zr1394_14_s3_R1.fastq.gz | 11914441 | ss3_14B |
| zr1394_14_s4_R1.fastq.gz | 29782244 | ss3_14B |
| zr1394_14_s5_R1.fastq.gz | 29515814 | ss3_14B |
| zr1394_14_s6_R1.fastq.gz | 29473848 | ss3_14B |
| zr1394_15_s1_R1.fastq.gz | 10879464 | ss3_15B |
| zr1394_15_s2_R1.fastq.gz | 10267923 | ss3_15B |
| zr1394_15_s3_R1.fastq.gz | 9425665  | ss3_15B |
| zr1394_15_s4_R1.fastq.gz | 23084106 | ss3_15B |
| zr1394_15_s5_R1.fastq.gz | 22853637 | ss3_15B |
| zr1394_15_s6_R1.fastq.gz | 22920249 | ss3_15B |
| zr1394_16_s1_R1.fastq.gz | 11242167 | ss3_16B |
| zr1394_16_s2_R1.fastq.gz | 10639584 | ss3_16B |
| zr1394_16_s3_R1.fastq.gz | 9717312  | ss3_16B |
| zr1394_16_s4_R1.fastq.gz | 25050434 | ss3_16B |
| zr1394_16_s5_R1.fastq.gz | 25317275 | ss3_16B |
| zr1394_16_s6_R1.fastq.gz | 25082606 | ss3_16B |
| zr1394_17_s1_R1.fastq.gz | 6292243  | ss3_20  |
| zr1394_17_s2_R1.fastq.gz | 5878505  | ss3_20  |
| zr1394_17_s3_R1.fastq.gz | 5300767  | ss3_20  |
| zr1394_17_s4_R1.fastq.gz | 14329557 | ss3_20  |
| zr1394_17_s5_R1.fastq.gz | 14186344 | ss3_20  |
| zr1394_17_s6_R1.fastq.gz | 14214584 | ss3_20  |
| zr1394_18_s1_R1.fastq.gz | 8197198  | ss5_18  |
| zr1394_18_s2_R1.fastq.gz | 7871675  | ss5_18  |
| zr1394_18_s3_R1.fastq.gz | 6898091  | ss5_18  |
| zr1394_18_s4_R1.fastq.gz | 18627445 | ss5_18  |
| zr1394_18_s5_R1.fastq.gz | 18447543 | ss5_18  |
| zr1394_18_s6_R1.fastq.gz | 18484693 | ss5_18  |
| zr1394_1_s1_R1.fastq.gz  | 6768171  | hc1_2B  |
| zr1394_1_s2_R1.fastq.gz  | 7088611  | hc1_2B  |
| zr1394_1_s3_R1.fastq.gz  | 6127974  | hc1_2B  |
| zr1394_1_s4_R1.fastq.gz  | 15875631 | hc1_2B  |
| zr1394_1_s5_R1.fastq.gz  | 15747941 | hc1_2B  |
| zr1394_1_s6_R1.fastq.gz  | 15775841 | hc1_2B  |
| zr1394_2_s1_R1.fastq.gz  | 7073025  | hc1_4B  |
| zr1394_2_s2_R1.fastq.gz  | 6596118  | hc1_4B  |
| zr1394_2_s3_R1.fastq.gz  | 6079643  | hc1_4B  |
| zr1394_2_s4_R1.fastq.gz  | 15635185 | hc1_4B  |
| zr1394_2_s5_R1.fastq.gz  | 15492802 | hc1_4B  |
| zr1394_2_s6_R1.fastq.gz  | 15538451 | hc1_4B  |
| zr1394_3_s1_R1.fastq.gz  | 7293076  | hc2_15B |
| zr1394_3_s2_R1.fastq.gz  | 6737811  | hc2_15B |
| zr1394_3_s3_R1.fastq.gz  | 6144269  | hc2_15B |
| zr1394_3_s4_R1.fastq.gz  | 16379997 | hc2_15B |
| zr1394_3_s5_R1.fastq.gz  | 16260168 | hc2_15B |
| zr1394_3_s6_R1.fastq.gz  | 16286455 | hc2_15B |
| zr1394_4_s1_R1.fastq.gz  | 6649632  | hc2_17  |
| zr1394_4_s2_R1.fastq.gz  | 6270620  | hc2_17  |
| zr1394_4_s3_R1.fastq.gz  | 5813100  | hc2_17  |
| zr1394_4_s4_R1.fastq.gz  | 15241034 | hc2_17  |
| zr1394_4_s5_R1.fastq.gz  | 15080117 | hc2_17  |
| zr1394_4_s6_R1.fastq.gz  | 15090774 | hc2_17  |
| zr1394_5_s1_R1.fastq.gz  | 7149560  | hc3_1   |
| zr1394_5_s2_R1.fastq.gz  | 6855766  | hc3_1   |
| zr1394_5_s3_R1.fastq.gz  | 6226422  | hc3_1   |
| zr1394_5_s4_R1.fastq.gz  | 16122713 | hc3_1   |
| zr1394_5_s5_R1.fastq.gz  | 15952921 | hc3_1   |
| zr1394_5_s6_R1.fastq.gz  | 15974422 | hc3_1   |
| zr1394_6_s1_R1.fastq.gz  | 6614004  | hc3_5   |
| zr1394_6_s2_R1.fastq.gz  | 6355162  | hc3_5   |
| zr1394_6_s3_R1.fastq.gz  | 5529830  | hc3_5   |
| zr1394_6_s4_R1.fastq.gz  | 15735916 | hc3_5   |
| zr1394_6_s5_R1.fastq.gz  | 15596312 | hc3_5   |
| zr1394_6_s6_R1.fastq.gz  | 15612183 | hc3_5   |
| zr1394_7_s1_R1.fastq.gz  | 7571742  | hc3_7   |
| zr1394_7_s2_R1.fastq.gz  | 7125072  | hc3_7   |
| zr1394_7_s3_R1.fastq.gz  | 6436872  | hc3_7   |
| zr1394_7_s4_R1.fastq.gz  | 16920844 | hc3_7   |
| zr1394_7_s5_R1.fastq.gz  | 16731051 | hc3_7   |
| zr1394_7_s6_R1.fastq.gz  | 16747458 | hc3_7   |
| zr1394_8_s1_R1.fastq.gz  | 6146166  | hc3_10  |
| zr1394_8_s2_R1.fastq.gz  | 5775399  | hc3_10  |
| zr1394_8_s3_R1.fastq.gz  | 5262335  | hc3_10  |
| zr1394_8_s4_R1.fastq.gz  | 13117656 | hc3_10  |
| zr1394_8_s5_R1.fastq.gz  | 12994067 | hc3_10  |
| zr1394_8_s6_R1.fastq.gz  | 13024791 | hc3_10  |
| zr1394_9_s1_R1.fastq.gz  | 11259296 | hc3_11  |
| zr1394_9_s2_R1.fastq.gz  | 11063708 | hc3_11  |
| zr1394_9_s3_R1.fastq.gz  | 9830662  | hc3_11  |
| zr1394_9_s4_R1.fastq.gz  | 26183621 | hc3_11  |
| zr1394_9_s5_R1.fastq.gz  | 25958649 | hc3_11  |
| zr1394_9_s6_R1.fastq.gz  | 26004238 | hc3_11  |

---


