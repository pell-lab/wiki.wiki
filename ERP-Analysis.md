## Preliminaries  
This entry assumes that you already completed all the steps described in the entry [EEG Preprocessing with EEGlab](https://github.com/pell-lab/wiki/wiki/EEG-Preprocessing-with-EEGlab). Thus, at this stage, you should have access to averaged ERPsets. In the previous entry, you created a series of folders containing the datasets at each (pre)processing stage, up until the directory `12.Average`. Now you could also have `13.Grand_average` (this folder should contain your grand average ERPset for data visualization) and `14.statistics`. You can use the latter to have all your measure extraction and statistical analysis scripts, as well as data tables in one place.

Before proceeding to the following steps, make sure to load all the ERPsets in your `12.Average` folder (ERPLAB > Load existing ERPsets > then use shift or ctrl to select multiple ERPset files at the same time).

## Peak Latency Detection

You may want to detect where the early components in your data peak (e.g., N100 or p200). To achieve this you will use the EEGLAB function `pop_geterpvalues()`. It takes as arguments: a sensible time window within which you want to find the peak latency, the bins (according to your bin assignment file) that you want to consider, and which ERPsets you want to use (i.e., which subjects to consider), among others. See the [documentation](https://github.com/ucdavis/erplab/blob/master/pop_functions/pop_geterpvalues.m) for details. You can download [this script](https://github.com/pell-lab/wiki/blob/main/erp_analysis/PeakLatencyDetection.m) that we have used in the lab and adapt it to your experiment. IMPORTANT: remember to change the target directories in each call to the function to match your current environment.

This will generate a text or CSV file with the peak latency values for each bin at each channel and for each subject. Now you have to compute the mean peak latency value for each of your bins of interest (across all channels and subjects). You can do this on your software of preference. I just do it in Excel. These mean peak latency values will be useful to define sensible time windows to compute N100 and P200 mean amplitudes.

## Mean Amplitude Extraction

Now it is time to compute the mean amplitude values (although you could choose another type of measure instead) that will be later used for statistical testing. Again you will use the EEGLAB function `pop_geterpvalues()`, but now specifying that the measure to be extracted is mean amplitude (`'meanbl'`). See the [documentation](https://github.com/ucdavis/erplab/blob/master/pop_functions/pop_geterpvalues.m) again for details. And, here too, you can download [a script](https://github.com/pell-lab/wiki/blob/main/erp_analysis/MeasureExtractionOnset.m) that we have used in the lab and adapt it to your experiment.

Again, this will generate a TXT or CSV data table containing all the mean amplitude values for each bin at each electrode and for each subject. These files are the ones you will be using for statistical testing. Note that a naming convention you can use is of the type "N100_onset_95-155.txt", which would indicate that the values correspond to: a) the N100 ERP, b) the onset of the acoustic signal, and c) a time window from 95ms to 155ms after sentence onset.

## Statistical Testing

For statistical testing, we will use R.


 




