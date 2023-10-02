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

For statistical testing, we will use R. For this example, I used our accent perception in emotional utterances data. We were trying to look at the impact of an accent (native vs foreign) and utterance type (critique vs praise) on processing of spoken language as reflected in various ERPs. For the sake of brevity here I will just consider on the ERPs at sentence onset. [Here is the complete example script](https://github.com/pell-lab/wiki/blob/main/erp_analysis/erp_statistical_testing_sample.R) for analysing these data. 

The following R libraries are required, so make sure to have them installed beforehand:

```{r}
library(dplyr)
library(readr)
library(tidyr)
library(lme4)
library(lmerTest)
library(emmeans)
```
The first three libraries are for data reading and wrangling, whereas the other three libraries are for statistical modeling.

An important early step is to define your regions of interest (ROIs). A common assignation of electrodes to different ROIs that we have used in the lab [can be found here](https://github.com/pell-lab/wiki/blob/main/erp_analysis/rois.csv). Read that file and save it as a new variable in your workspace:

```{r}
rois <- read_csv("data/rois.csv") %>% mutate(ROI = factor(ROI))
```

Then, of course, load all the ERP mean amplitude files generated in previous steps: 
```{r}
n100 <- read_table("data/N1Onset95-155.txt") %>% rename ("n100" = "value")
p200 <- read_table("data/P2Onset210-270.txt") %>% rename ("p200" = "value")
lpp_ons <- read_table("data/LPP_Onset_600-1000.txt") %>%  rename("lpp" = "value")
```

Here, a crucial step is to integrate these dataframes and the ROI information into a single comprehensive dataframe, and wrangle it to be tidy. In particular, in the next chunk of code I do the following:

1. **join** the n100 dataframe with the p200 and LPP dataframes.
2. **separate** the ERPset filename and keep only the subject ID for each datapoint.
3. **mutate** the dataframe to turn relevant variables into factors, and add a new variable, `ROI`, that maps each electrode to its corresponding ROI (as defined in our `rois` table).
4. **filter** out electrodes that don't belong to any ROI.
5. **select** and keep only the columns that we need. 

```{r}
onset_mean_amp <- n100 %>% 
  inner_join(p200) %>%
  inner_join(lpp_ons) %>% 
  separate(ERPset, c("subject", NA)) %>% 
  mutate(
    chlabel = factor(chlabel),
    binlabel = factor(binlabel),
    subject = factor(subject),
    ROI = factor(case_when(
      chlabel %in% rois[rois$ROI == "LeftAnterior",]$chlabel ~ "left_anterior",
      chlabel %in% rois[rois$ROI == "LeftCentral",]$chlabel ~ "left_central",
      chlabel %in% rois[rois$ROI == "LeftPosterior",]$chlabel ~ "left_posterior",
      chlabel %in% rois[rois$ROI == "MedialAnterior",]$chlabel ~ "medial_anterior",
      chlabel %in% rois[rois$ROI == "MedialCentral",]$chlabel ~ "medial_central",
      chlabel %in% rois[rois$ROI == "MedialPosterior",]$chlabel ~ "medial_posterior",
      chlabel %in% rois[rois$ROI == "RightAnterior",]$chlabel ~ "right_anterior", 
      chlabel %in% rois[rois$ROI == "RightCentral",]$chlabel ~ "right_central",
      chlabel %in% rois[rois$ROI == "RightPosterior",]$chlabel ~ "right_posterior",
      TRUE ~ "none")),
    ROI = relevel(ROI, ref = "medial_central")) %>% 
  filter(ROI != "none") %>% 
  dplyr::select(subject, chlabel, bini, binlabel, n100, p200, lpp, ROI)
```






