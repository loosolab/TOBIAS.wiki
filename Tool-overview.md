```` 
$ TOBIAS
 ______________________________________________________________________________
|                                                                              |
|                                ~ T O B I A S ~                               |
|                    Transcription factor Occupancy prediction                 |
|                       By Investigation of ATAC-seq Signal                    |
|______________________________________________________________________________|

Usage: TOBIAS <TOOLNAME> [arguments]

Tools for footprinting analysis:
   ATACorrect           Correct reads with regards to Tn5 sequence bias
   FootprintScores      Calculate footprint scores from cutsites
   BINDetect            Detects TF binding from footprints

Tools for working with motifs/TFBS:
   TFBScan              Identify positions of TFBS given sequence and motifs
   FormatMotifs         Utility to deal with motif files
   ScoreBed             Score .bed-file with signal from .bigwig-file(s)

Visualization tools:
   PlotAggregate        Aggregate of .bigwig-signal across TF binding sites
   PlotHeatmap          Heatmap of .bigwig-signal across TF binding sites
   PlotBINDetect        Plotting function from BINDetect (to re-plot output)
   PlotChanges          Plot changes in TF binding across multiple conditions (from BINDetect output)

Miscellaneous tools:
   MergePDF             Merge pdf files to one
   SubsampleBam         Subsample a .bam-file using samtools

For help on each tool, please run: TOBIAS <TOOLNAME> --help

```