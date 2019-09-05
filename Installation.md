### Quick start
We recommend to install the TOBIAS package within a [conda](https://conda.io/docs/user-guide/tasks/manage-environments.html) environment:
```bash
$ git clone https://github.molgen.mpg.de/loosolab/TOBIAS
$ cd TOBIAS
$ conda env create -f snakemake_pipeline/environments/tobias.yaml
$ source activate TOBIAS_ENV
$ python setup.py install
```


The TOBIAS tools will then be available from the commandline:
``` 
$ TOBIAS (...)
```

Description of each tool is found by running
``` TOBIAS 'TOOLNAME' --help ```
or in the [Tool overview](https://github.molgen.mpg.de/loosolab/TOBIAS/wiki/Tool-overview).


------------------------

#### Local installation
To install the TOBIAS tools within your current python installation, simply run:
````bash
$ git clone https://github.molgen.mpg.de/loosolab/TOBIAS
$ cd TOBIAS
$ python setup.py install
````

The requirements for the TOBIAS python package is:
- python=3
- pysam
- pybigwig
- pybedtools
- moods
- cython
- matplotlib
- numpy
- scipy
- pypdf2
- scikit-learn
- pandas
- xlsxwriter
- seaborn

