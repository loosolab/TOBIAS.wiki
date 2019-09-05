### Background
<img width=600 src="https://github.molgen.mpg.de/loosolab/TOBIAS/blob/master/figures/footprinting.png">

---------------

### Input     

* --signal   
Signal bigwig containing cutsites per basepair - e.g. {prefix}_corrected.bw from ATACorrect

* --regions    
Limits the computation of footprints to regions found in --regions .bed-file (in most cases the peaks of accessible chromatin).

### Output    

* Bigwig containing calculated footprint scores. Positions with no score assigned can be interpreted as 0.
