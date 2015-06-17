## required software:
* python with scipy, numpy, argparse and mne-python installed
* Matlab with EEGLab - obviously ;-)

## conversion from FIF to MAT
Run the python script [fif2mat.py](<../../blob/master/scripts/eeglab/fif2mat.py>) like this for each subject:  

      ./fif2mat.py P01-raw.fif P01-eegdata.mat P01-events.mat  

This will create two MAT files - one with the EEG data and one with the event markers extracted from the stim channel.

## import into EEGLab
* Use the pop_importegimat() function to load the raw EEG data.
* Remove the stim channel (the last one).
* Set the channel locations using the file [biosemi64_NoM.locs](<../../blob/master/scripts/eeglab/biosemi64_NoM.locs>).
* Override EEG.event with the data from the events file.
For an example of how to do this, see the script [import_raw.m](<../../blob/master/scripts/eeglab/import_raw.m>).
