## Devine Lab Wiki

This repo and Wiki are to document the work in Spring of 2024. Initially this work involves getting the Repeatmasking to work on some 
sequences. I'll beautify this later but in the interest of getting down some practical information it will be pretty bar. Check the side bar for sections of interest.

## Best Machine Size

I had originally installed RepeatMasker on an Amazon c4.8xlarge machine which worked okay for the masking but the job would always die in the ProcessRepeats phase due likely to memory constraints. I then chopped up the large fasta file into individual fastas and attempted to RepeatMask then individually which looks like it would work but noticed that ProcessRepeats doesn't really use multiple CPUs so it's something of a waste to run these jobs sequentially. I could if I wanted to, install slurm and just batch them but decided to go with a c5.18xlarge which should have adequate memory to quickly mask the single file and do the ProcessRepeats. 

## Input File

The file itself is HG02282.vrk-ps-sseq.asm-hap1.fasta and has the following characteristics. There are 98 FASTA files contained in this one file.

```
grep -c ">" HG02282.vrk-ps-sseq.asm-hap1.fasta
98
```

So I put together a BioPython script called size.oy to figure out how many characters each sub FASTA file has. Here is the result in decreasing size. 

```
haplotype1-0000022: 242195854
haplotype1-0000012: 183379609
haplotype1-0000014: 147701273
haplotype1-0000034: 145504130
haplotype1-0000021: 144429152
haplotype1-0000006: 134351080
haplotype1-0000038: 134169555
haplotype1-0000025: 131458790
haplotype1-0000017: 130401027
haplotype1-0000020: 123049660
haplotype1-0000011: 107590042
haplotype1-0000024: 104430675
haplotype1-0000028: 103971151
haplotype1-0000030: 103593154
haplotype1-0000010: 102416767
haplotype1-0000033: 100246687
haplotype1-0000002: 95746813
haplotype1-0000037: 95674451
haplotype1-0000026: 91433187
haplotype1-0000019: 65131221
haplotype1-0000003: 60442774
haplotype1-0000004: 57280602
haplotype1-0000001: 56385715
haplotype1-0000040: 44480710
haplotype1-0000032: 42484546
haplotype1-0000013: 41202753
haplotype1-0000031: 40772152
haplotype1-0000042: 39875422
haplotype1-0000036: 35496959
haplotype1-0000023: 30873083
haplotype1-0000015: 26305047
haplotype1-0000005: 24782800
haplotype1-0000016: 22669994
haplotype1-0000041: 3810279
haplotype1-0000018: 3459657
haplotype1-0000035: 3103354
haplotype1-0000029: 2819788
haplotype1-0000039: 2584007
haplotype1-0000007: 2445262
haplotype1-0000027: 1944210
haplotype1-0000008: 1214443
haplotype1-0000009: 973462
haplotype1-0000089: 603597
haplotype1-0000096: 598513
haplotype1-0000090: 515432
haplotype1-0000083: 478621
haplotype1-0000078: 404751
haplotype1-0000100: 359011
haplotype1-0000056: 281243
haplotype1-0000060: 188301
haplotype1-0000107: 168240
haplotype1-0000101: 144321
haplotype1-0000071: 138180
haplotype1-0000076: 102298
haplotype1-0000077: 102298
haplotype1-0000072: 92415
haplotype1-0000070: 91836
haplotype1-0000046: 64589
haplotype1-0000084: 64327
haplotype1-0000059: 63808
haplotype1-0000087: 59387
haplotype1-0000099: 58155
haplotype1-0000085: 51362
haplotype1-0000086: 44712
haplotype1-0000106: 43657
haplotype1-0000058: 40878
haplotype1-0000074: 37494
haplotype1-0000080: 33957
haplotype1-0000048: 32149
haplotype1-0000062: 30507
haplotype1-0000105: 29196
haplotype1-0000075: 27822
haplotype1-0000098: 27697
haplotype1-0000082: 26212
haplotype1-0000088: 25442
haplotype1-0000069: 25227
haplotype1-0000095: 24021
haplotype1-0000067: 23465
haplotype1-0000093: 23096
haplotype1-0000068: 22377
haplotype1-0000066: 21748
haplotype1-0000047: 21639
haplotype1-0000097: 21382
haplotype1-0000073: 20386
haplotype1-0000063: 20052
haplotype1-0000057: 19895
haplotype1-0000104: 19267
haplotype1-0000065: 18777
haplotype1-0000079: 17883
haplotype1-0000081: 17838
haplotype1-0000064: 17193
haplotype1-0000043: 16802
haplotype1-0000094: 16734
haplotype1-0000045: 16668
haplotype1-0000044: 16390
haplotype1-0000091: 16382
haplotype1-0000061: 15088
haplotype1-0000092: 14867
```

## Running RepeatMasker

So getting RepeatMasker installed while not hard is a bit tedious just because you have to download and install various pieces of software and make sure they are all in the right place. The main RepeatMasker code and instructions can be found [here](https://www.repeatmasker.org/RepeatMasker/). It requires:

Unix system with perl 5.8.0 or higher installed
Python 3 and the h5py python library.

    See https://docs.h5py.org/en/latest/build.html for installation instructions.

Sequence Search Engine
RepeatMasker uses a sequence search engine to perform it's search for repeats. Currently Cross_Match, RMBlast and WUBlast/ABBlast are supported. You will need to obtain one or the other of these and install them on your system.

    For Cross_Match go to http://www.phrap.org/ You will want to select "Phred/Phrap/Consed" as Cross_Match is part of the Phrap package.
    For RMBlast ( NCBI Blast modified for use with RepeatMasker/RepeatModeler ) please go to our download page: http://www.repeatmasker.org/rmblast. It is highly recommended to use 2.13.0 or higher.
    For HMMER please download the v3.2.1 version here: http://hmmer.org/
    For ABBlast/WUBlast go to [ NOTE: Rights to BLAST 2.0 (WU-BLAST) have been acquired by Advanced Biocomputing, LLC. http://blast.advbiocomp.com/licensing/ RepeatMasker 3.2.8 and above fully support both variants ] 

TRF - Tandem Repeat Finder, G. Benson et al.
You can obtain a free copy at http://tandem.bu.edu/trf/trf.html. RepeatMasker was developed using TRF version 4.0.9
Repeat Database
RepeatMasker can be used with custom libraries, or with Dfam out of the box. Dfam is an open database of transposable element (TE) profile HMM models and consensus sequences. The current release of RepeatMasker is shipped without a database, however a minimal version of Dfam 3.8 ( root partition ) can be downloaded automatically by the configure script. Additional taxa partitions may be downloaded and configured at any time.