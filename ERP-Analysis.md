## Preliminaries  
This entry assumes that you already completed all the steps described in the entry [EEG Preprocessing with EEGlab](https://github.com/pell-lab/wiki/wiki/EEG-Preprocessing-with-EEGlab). Thus, at this stage, you should have access to averaged ERPsets. In the previous entry, we created a series of folders containing the datasets at each (pre)processing stage, up until the directory `12.Average`. Now we could also have `13.Grand_average` (this folder should contain our grand average ERPset for data visualization) and `14.statistics`. We can use the latter to store all our measure extraction and statistical analysis scripts as well as data tables in one place.

Before moving on to the following steps, make sure to load all the ERPsets in your `12.Average` folder (ERPLAB > Load existing ERPsets > then use shift or ctrl to select multiple ERPset files at the same time).

## Peak Latency Detection

You may want to detect where the early components in your data peak (e.g., N100 or p200). To achieve this we will use the EEGLAB function `pop_geterpvalues()`. It takes as arguments: a sensible time window within which we expect to find the peak latency, bins (according to our bin assignment file) that we want to consider, and which ERPsets we want to use (i.e., which subjects to consider), among others. See the [documentation](https://github.com/ucdavis/erplab/blob/master/pop_functions/pop_geterpvalues.m) for details. You can download [this script](https://github.com/pell-lab/wiki/blob/main/erp_analysis/PeakLatencyDetection.m) that we have used in the lab and adapt it to your experiment. IMPORTANT: remember to change the target directories in each call to the function to match your current working directory.

This will generate a text or CSV file with the peak latency values for each bin at each channel and for each subject. Now we have to compute the mean peak latency value for each of your bins of interest (across all channels and subjects). You can do this on your software of preference. Many just prefer doing this in Microsoft Excel! These mean peak latency values will be useful to define sensible time windows to compute N100 and P200 mean amplitudes.

## Mean Amplitude Extraction

Now it is time to compute the mean amplitude values (although you could choose another type of measure instead) that will be later used for statistical testing. Again we will use the EEGLAB function `pop_geterpvalues()`, but now specifying that the measure to be extracted is mean amplitude (`'meanbl'`). See the [documentation](https://github.com/ucdavis/erplab/blob/master/pop_functions/pop_geterpvalues.m) again for details. And, here too, you can download [a script](https://github.com/pell-lab/wiki/blob/main/erp_analysis/MeasureExtractionOnset.m) that we have used in the lab and adapt it to your experiment.

Again, this will generate a TXT or CSV data table containing all the mean amplitude values for each bin at each electrode and for each subject. These files are the ones we will be using for statistical testing. Note that a naming convention you can use is of the type "N100_onset_95-155.txt", which would indicate that the values correspond to: a) the N100 ERP, b) the onset of the acoustic signal, and c) a time window from 95ms to 155ms after sentence onset. The example in this entry uses that naming convention.

## Statistical Testing

For statistical testing, we will use R. For this example, data from our *accent perception in emotional utterances* experiment is used. We were trying to look at the impact of an accent (native vs foreign) and utterance type (critique vs praise) on processing of spoken language as reflected in various ERPs. For the sake of brevity, here we just consider the ERPs at sentence onset. [Here is the complete sample script](https://github.com/pell-lab/wiki/blob/main/erp_analysis/erp_statistical_testing_sample.R) for analysing these data. 

The following R libraries are required, so make sure to have them installed beforehand. The first three libraries are for data reading and wrangling, whereas the other three libraries are for statistical modeling.

```R
library(dplyr)
library(readr)
library(tidyr)
library(lme4)
library(lmerTest)
library(emmeans)
```

An important early step is to define our regions of interest (ROIs). A common assignation of electrodes to different ROIs that we have used in the lab [can be found here](https://github.com/pell-lab/wiki/blob/main/erp_analysis/rois.csv). We must import that file and save it as a new variable in our workspace (note that an assumption throughout this entry is that all such files are stored in a `data` subdirectory):

```R
rois <- read_csv("data/rois.csv") %>% mutate(ROI = factor(ROI))
```

Then, we load all the ERP mean amplitude files generated in previous steps: 
```R
n100 <- read_table("data/N1Onset95-155.txt") %>% rename ("n100" = "value")
p200 <- read_table("data/P2Onset210-270.txt") %>% rename ("p200" = "value")
lpp_ons <- read_table("data/LPP_Onset_600-1000.txt") %>%  rename("lpp" = "value")
```

Here, a crucial step is to integrate these dataframes and the ROI information into a single comprehensive dataframe, and wrangle it to be tidy. In particular, in the next chunk of code we do the following:

1. **join** the n100 dataframe with the p200 and LPP dataframes.
2. **separate** the ERPset filename and keep only the subject ID for each datapoint.
3. **mutate** the dataframe to turn relevant variables into factors, and add a new variable, `ROI`, that maps each electrode to its corresponding ROI (as defined in our `rois` table).
4. **filter** out electrodes that don't belong to any ROI.
5. **select** and keep only the columns that we need. 

```R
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

At this point we could go ahead and fit our statistical models using the different ERP bins as independent variables. However, if we have more than two conditions, bins will represent all their possible combinations separately and we won't be able to get a statistic for interaction effects of interest. In other words, and taking as example the dataset we're working with in this entry, we would be only be able to compute the effect of `bin` (`native-praise`, `native-critique`, `foreign-praise`, `foreign-critique`) and its associated statistic, but we would not be able to get a statistic for the interaction effect of accent and type of utterance (`accent` * `type`). To solve this, it is possible to `separate()` the `bin` column into several columns (in the current example, `accent`, `type`, and `speaker_sex`).

This is done in the following code chunk. We are also further tidying the dataframe, filtering conditions of interest (we only want to look at `accent` and `type` for now), turning them into categorical variables (`factor()`), and setting the reference level for the constrasts (`relevel()`).

```R
onset_mean_amp_tidy <- onset_mean_amp %>% 
  separate(binlabel, into = c(NA, NA, "accent", "type", "sp_sex"), remove = F) %>% 
  filter(accent %in% c("foreign", "native"),
         type %in% c("critiques", "praises"),
         is.na(sp_sex)) %>% 
  mutate(accent = factor(accent), # turn into factors
         type = factor(type),
         sp_sex = factor("omni")) %>% 
  mutate(accent = relevel(accent, ref = "native"), # set reference for contrasts
         type = relevel(type, ref = "praises"))
```

Everything is now set to fit the Linear Mixed-Effects models. For instance, here we want to model the mean amplitude of the N100 component as a function of accent, type of utterance, ROI, and their interaction, with by-participant random intercepts and slopes. 

```R
mod <- lmer(n100 ~ accent * type * ROI + (accent * type | subject), data = onset_mean_amp_tidy, REML = FALSE)
anova(mod)
```

The resulting ANOVA-type table provides information about the fixed effects and their interaction. Here we can see, for instance, if accent and type of utterance have a significant interaction overall.

However, in order to look at the effects of each combination of `accent` and `type` at each `ROI`, it is necessary to compute their Estimated Marginal Means:

```R
emm <- emmeans(mod, pairwise ~ accent*type | ROI, adjust = "Tukey")
summary(emm)
```

The resulting table provides all the relevant statistics, including corrected p-values for each condition and scalp region, and direction of the effects. To look at other ERP components, repeat the last two steps with the necessary modifications.