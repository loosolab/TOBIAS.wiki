
Comparison of signal across different bigwigs   
```TOBIAS PlotHeatmap --TFBS control_bound.bed control_unbound.bed --signals uncorrected.bw corrected.bw --output heatmap.pdf```

Comparison of TFBS subsets for different conditions (number of --TFBS must match number of --signals)   
```TOBIAS PlotHeatmap --TFBS control_bound.bed control_unbound.bed --TFBS treatment_bound.bed treatment_unbound.bed --signals control.bw treatment.bw --output heatmap.pdf```