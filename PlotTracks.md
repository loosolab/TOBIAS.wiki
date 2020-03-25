**PlotTracks: Plot IGV-style genomic signals such as cutsites and footprints across a selection of regions**

```
$ TOBIAS PlotTracks --bigwigs test_data/*cell_corrected.bw --bigwigs test_data/*cell_footprints.bw --regions test_data/plot_regions.bed --sites test_data/binding_sites.bed --highlight test_data/binding_sites.bed --gtf test_data/genes.gtf --colors red darkblue red darkblue
```
_~ 10 seconds_

---- 
## Example output

<img width=400 src="https://github.com/loosolab/TOBIAS/blob/master/figures/chr4-119628321-119629356.png">
<img width=400 src="https://github.com/loosolab/TOBIAS/blob/master/figures/chr4-163701830-163702617.png">
