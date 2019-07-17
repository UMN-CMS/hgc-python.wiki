This page serves to provide a set of instructions for running the analysis chain, as well as provide information in order to customize the analysis chain for a specific detector setup.

# Running the Data Processing Chain
## Unpacking the Data
The raw data is unpacked with the `unpackRaw.py` script. Run `./unpackRaw.py --help` to see a list of available options.

## Hit Reconstruction
The unpacked data is converted into hits using the `hitReco.py` script. Run `./hitReco.py` to see a list of available options.

The default hit selection criteria is extremely basic. A more selective criteria should be implemented for your specific setup.

The reconstructed data can then be used for data analysis.

# Data Analysis
An example data analyzer `exampleAnalyzer.py` is provided. This produces a 2-dimensional histogram of the low gain ADC waveforms (after common mode subtraction) using all events in `data/reco/run1.reco.npz`. For a 1000 event run on a dummy sensor, the output looks like:
![2-D Waveform Histogram](https://github.com/UMN-CMS/hgc-python/wiki/run1_waveforms.png)

# Data Format
## Raw
## Unpacked
## Reco
