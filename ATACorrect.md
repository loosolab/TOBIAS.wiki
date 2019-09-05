### Background
<img width=600 src="https://github.molgen.mpg.de/loosolab/TOBIAS/blob/master/figures/atacorrect.png">

---------------

### Input

* --bam  
A bam-file containing mapped ATAC-seq reads. Should have an associated .bam.bai index (else it will be created).
* --genome  
FASTA-file containing the genome to which the sequencing reads were mapped. Fasta headers should be in the format ">chr1", ">chr2" etc. The file should have an associated .fa.fai index (else it will be created). The genomic ranges of bam and fasta must match (ATACorrect will raise an error if not).
* --peaks  
A .bed-file containing peak regions, which are the regions of interest for doing subsequent footprinting. The peaks are used to calculate the read-in-peaks ratio for normalization.

Full input parameters can be found by running `TOBIAS ATACorrect --help`.

### Output
**{outdir}/**
* _{prefix}_\_uncorrected.bw  
 The uncorrected cutsite signal representing observed reads in basepair resolution (every read is shifted by +4/-5 and counted as the start of the read). This track is normalized for sequencing depth but not corrected in terms of Tn5 bias.

* _{prefix}_\_bias.bw  
  The raw bias score against the PWM/DWM bias matrix. This is purely based on sequence.

* _{prefix}_\_expected.bw  
  This is the expected cutsite signal given the influence of bias. It is the raw bias score scaled towards the sum of cuts in the region, and can be directly compared to the uncorrected signal.

* _{prefix}_\_corrected.bw  
  This is the corrected cutsite signal and will contain both positive and negative values for positions respectively more or less cut than expected.  

* _{prefix}_\_atacorrect.pdf  
  A .pdf-file showing the observed Tn5 bias before and after correction.

