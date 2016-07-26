Welcome to the SLRsummary wiki!

The purpose of this wiki is to explain how to use a script that turns the lost repeats results of ROP into two files, one human-readable TSV file and one graphing-ready CSV output file that both summarize the data into numeric tables.

**Part 1: Important Things to Know Before Using the Script**

The SLR script requires a file, "allelements.txt", in the same directory location as the script itself.  This file should include all elements that the reads are matched up to.

For example:


    HERVH-ERV1-Eutheria
    X21_LINE-CR1-Mammalia
    UCON50-hAT-Mammalia
    Charlie22a-hAT-Mammalia
    PrimLTR79-ERV1-Homo sapiens
    LTR89-ERV3-Mammalia
    TIGGER5-Mariner/Tc1-Homo sapiens
    LTR25-int-ERV1-Primates
    HERV18-Endogenous Retrovirus-Homo sapiens
    UCON55-SINE2/tRNA-Mammalia
    MER21I-ERV1-Homo sapiens
    LTR1F2-ERV1-Primates
    Tigger3c-Mariner/Tc1-Primates
    LTR13-ERV2-Homo sapiens
    X9a_DNA-DNA transposon-Mammalia
    EUTREP16-EUTREP16-Eutheria
    UCON96-Repetitive element-Mammalia
    LTR14B-ERV2-Homo sapiens
    ALR2-SAT-Homo sapiens

 Both output files will return the number of reads that matched to each element, even in that number is 0.  See more details below for more information about the organization of the output files.



**Part 2: Parameters the Script Takes**

The script takes two parameters.  

**First,** it takes in a tsv file (or other text file) of ROP output data.  The absolute path of the data should be provided after the python script is called.  The file of output results should look like this:

    HWI-D00108:213:C3U67ACXX:1:1101:3247:8212/1	L1MB4-L1-Homo	87.30	63	7	1	37	98	686	624 1e-14	73.1
    HWI-D00108:213:C3U67ACXX:1:1101:10036:9092/1	AluYk11-SINE1/7SL-Primates	93.00	100	7	0	1	100	157	256	6e-37	 147
    HWI-D00108:213:C3U67ACXX:1:1101:2558:9457/1	L1HS-L1-Homo	100.00	100	0	0	1	100	5074	5173	1e-48	 185
    HWI-D00108:213:C3U67ACXX:1:1101:2558:9457/2	L1HS-L1-Homo	97.96	98	1	1	1	98	5270	5174	1e-43	 169
    HWI-D00108:213:C3U67ACXX:1:1101:19140:9848/2	AluSz	92.41	79	6	0	1	79	64	142	6e-27	 113
    HWI-D00108:213:C3U67ACXX:1:1101:18630:10959/2	AluSg7-SINE1/7SL-Primates	91.58	95	6	2	1	95	133	41	6e-32	 130
    HWI-D00108:213:C3U67ACXX:1:1101:20536:14815/1	L1PA5-L1-Homo	98.96	96	1	0	1	96	182	87	1e-44	 172
    HWI-D00108:213:C3U67ACXX:1:1101:12048:16383/1	SVA_F-SINE-Homo	95.45	44	2	0	13	56	373	330	3e-14	71.3
    HWI-D00108:213:C3U67ACXX:1:1101:2876:16715/1	AluYb8a1-SINE1/7SL-Homo	97.96	49	1	0	1	49	49	1	1e-18	86.1
    HWI-D00108:213:C3U67ACXX:1:1101:2131:19253/1	CER-SAT-Homo	90.72	97	9	0	4	100	170	266	6e-32	 130


and a possible absolute path might look like this:

    /u/home/k/kwesel/scratch/repeatLostGTEX/data/G41588.GTEX-WY7C-2026.1.unmapped_trim_after_rRNA.fasta_after_rRNA_lostHuman.fasta_lostRepeats_blastFormat6.tsv


Important things to note about the ROP output parameter:  The name of the read itself (HWI-D00108-etc.) should be in the first column, and the element name (L1MB4-L1-Homo) should be in the second column.


**Second,** the script takes the directory of where the two output files should be saved.  This parameter should be a folder as opposed to a file.  The absolute path of a directory to save results in might look like this:

    /u/home/k/kwesel/scratch/repeatLostGTEX/results


Important things to note about the output location parameter:  There should NOT be an additional slash at the end of the absolute path: (not results/). 


**Example of a correct call to the script:**


    python ~/newcode/examplescript.py /u/home/k/kwesel/scratch/repeatLostGTEX/data/G60628.GTEX-13OVH-1826.2.unmapped_after_rRNA_lostHuman.fasta_lostRepeats_blastFormat6.tsv /u/home/k/kwesel/scratch/repeatLostGTEX/results




**Part 3: The Output Files from the Script**


Two output files will be created from the script.

First output file:

The first output file will be a vertical .tsv file of three columns, with the leftmost column storing every element, the middle column storing the number of reads for that element, and the rightmost column storing the frequency out of reads that matched to that element out of all reads.

An example of the vertical TSV output file:

```
Element Name                        Frequency 	Rel. Abundance (%) 
EuthAT-1-hAT-Eutheria                  0	    0.0
LTR22B2-ERV2-Homo                     12	    0.00712
L1MDA_5-L1-Eutheria                   34	    0.02017
CHARLIE5-hAT-Homo                      9	    0.00534
MER66B-ERV1-Homo                       3	    0.00178
EuthAT-N1-hAT-Eutheria                 0	    0.0
MER90a_LTR-ERV1-Eutheria               0	    0.0
LTR40C-ERV3-Homo                       3	    0.00178
X9c_DNA-DNA                            0	    0.0
HERVK11DI-ERV2-Homo                   21	    0.01246
UCON49-L2-Mammalia                     0	    0.0
UCON44-Repetitive                      0	    0.0
LTR87-ERV3-Eutheria                    1	    0.00059
MER34A1-ERV1-Eutheria                  3	    0.00178
MADE1-Mariner/Tc1-Homo                19	    0.01127
UCON78-DNA                             0	    0.0
MER66_I-ERV1-Homo                     13	    0.00771
MARE9-MARE9-Mammalia                   0	    0.0
MER76-int-ERV3-Eutheria                3	    0.00178

```


This .tsv output file will be saved with the name "OriginalName_relfreq.tsv" (refreq standing for "relative frequency"). 
 
An example of this output file's name:

    G41589.GTEX-WY7C-2226.1.unmapped_trim_after_rRNA.fasta_after_rRNA_lostHuman.fasta_lostRepeats_blastFormat6_relfreq.tsv




Second Output File:

The second output file is a two-row CSV file that is less human-readable, but can be used to turn the data into boxplot in a statistical program such as R.  

The first row 's first column says "File_Name" to label the file that will come below it in the second row, and then has every element, each one separated by commas.  



