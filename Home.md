## Devine Lab Wiki

This repo and Wiki are to document the work in Spring of 2024. Initially this work involves getting the Repeatmasking to work on some 
sequences. I'll beautify this later but in the interest of getting down some practical information it will be pretty bar. Check the side bar for sections of interest.

## Getting the Right Machine size

I had originally installed RepeatMasker on an Amazon c4.8xlarge machine which worked okay for the masking but the job would always die in the ProcessRepeats phase due likely to memory constraints. I then chopped up the large fasta file into individual fastas and attempted to RepeatMask then individually which looks like it would work but noticed that ProcessRepeats doesn't really use multiple CPUs so it's something of a waste to run these jobs sequentially. I could if I wanted to, install slurm and just batch them but decided to go with a c5.18xlarge which should have adequate memory to quickly mask the single file and do the ProcessRepeats. 

## Input File

The file itself is HG02282.vrk-ps-sseq.asm-hap1.fasta and has the following characteristics. There are 98 FASTA files contained in this one file.

```
grep -c ">" HG02282.vrk-ps-sseq.asm-hap1.fasta
98
``

