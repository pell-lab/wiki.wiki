
   
In this page we will see how to pre-process EEG data  using EEGlab. This tutorial assumes that you have raw data from BrainVision Recorder, in a 64-channel electrode set with 2 EOGs. If you have data in another format, the first few steps might be a little different, but the rest should be relatively similar.

For each of the following step, you should create a folder in which the resulting files will be saved (e.g., for step 2. Filtering, have a folder called "2. Filtering" in which you save the filtered datasets from each participant. At each step, datasets will have a new suffix (e.g., _filt) indicating the latest preprocessing step that was conducted.

Note that EEGlab is often updated and some of the commands and menus might have slightly different names than what this tutorial has.


This is just one way to process EEG data, and most ERP experiments in the lab followed this procedure. If you want to learn more about EEGlab and ERPlab, check out the website: https://sccn.ucsd.edu/eeglab/index.php

I also recommend reading _An Introduction to the Event-Related Potential Technique_ by Steven Luck:

Luck, S. J. (2014). An introduction to the event-related potential technique. MIT press.

It is available online through the [McGill library website](https://mcgill.on.worldcat.org/search/detail/881627504?datasource=library_web&search_field=all_fields&search=true&database=all&scope=wz%3A12129&format=&clusterResults=on&func=find-b&q=&topLod=0&queryString=luck%20introduction%20to%20erp&find=Go), and there should be a hardcopy in the lab as well.


# 0. Converting to SET files

* In Matlab, load eeglab (type eeglab in your command prompt)

* Go to _EEGLAB > File > Import data > Using EEGLAB functions and plugins > From Brain Vis. Rec. .vhdr file_

* Choose the .vhdr file for your raw data folder [Before that, you might need to open the .vhdr and .vmrk in “Edit with notepad”  and change the name: For .vhdr change DataFile = and MarkerFile= and for .vmrk change DataFile = ] 

* A popup window “Load a Brain Vision Data…” will appear. Do not insert anything. Just click ok. 

* Then another popup window “Dataset info”. Name it based on your naming convention (e.g., subXX - XX beign your subject number)

* Click _File > save current dataset_ and save in the “0. Converted to SET files” folder, this creates a .set file. Name it as subXX.set (or however you prefer).
  


# 1. Adding channel locations (_chan)

* Select _Edit > Channel locations_, which will bring up the window shown here:

![image](https://user-images.githubusercontent.com/77683517/212358399-973cecb2-d0c8-4ef5-88fe-e032f864b81d.png)

* Click Ok, and you will see the window shown here:

![image](https://user-images.githubusercontent.com/77683517/212358917-1e26cd7d-2266-4606-ad73-0485d577e697.png)

In this step EEGlab reads up the information about the EEG setup used and creates location coordinates for each electrode. You normally don't have to change anything. In case that there are no values in the coordinate boxes, check if there is missing spaces in the Channel label box. If yes, remove it from all channels and click on Look up locs. Check in all channels if the boxes are filled with values.

* Accept all of the default values and simply click OK. This will add the coordinates to the current dataset. 

* You can verify that the coordinates have been added by running a routine that plots topographic maps. Select Plot > Channel spectra and maps and select the default parameters in the window that appears, as shown in the screenshot below: 

![image](https://user-images.githubusercontent.com/77683517/212359336-ec15e2ff-9f28-4f6d-a0e3-462bacafe6af.png)

* Click OK and you will see the following plot:

![image](https://user-images.githubusercontent.com/77683517/212360538-e2b51088-296a-4b11-93f0-f9147056c40a.png)

This plot is also useful to determine potential issues with certain channels. Each plotline should have relatively the same shape; if one of them is flat, or way further from the others, it may be broken/very noisy. You can compare that with your notes during the experiment and later during the manual rejection. You don't have to do anything at this step yet - just make a note of it.

* Change the name of the dataset to subXX_chan so that you can differentiate between this version and the original version. To do this, select _Edit > Dataset info_. This will bring up the window shown below, and you should enter subXX_chan in the Dataset name field. Click OK, and then look in the Datasets menu. You should now see that it is named subXX_chan.

![image](https://user-images.githubusercontent.com/77683517/212360242-43b784d7-f360-4c93-a589-8bf21566392e.png)

* You can now save the modified dataset by selecting File > Save current dataset as and save in the folder "1. Locations_added" with the name (subXX_chan.set).
  

# 2. Filtering (_filt)

Now you need to filter the data (remove high- and low-frequency noise)

* Make "subXX_chan" the active Dataset (load it with File > Load existing dataset if necessary).  

* Select _ERPLAB > Filter & Frequency Tools > Filters for EEG data_. Set the parameters as shown in the screenshot below, selecting a high-pass filter with a cutoff at 0.1 Hz and a low-pass filter with a cutoff at 40 Hz. You should check the boxes for applying the filter to segments defined by boundary events (which you should always check unless you really know what you're doing) and for removing the mean value (which you should always do with DC recordings and which won't hurt for non-DC recordings).  

* Under Roll-off and filter order, put 24 in the first box.

![image](https://user-images.githubusercontent.com/77683517/212361183-11d31ec5-df7e-45bc-928b-6eff59fcc0a2.png)

* Once you've set the parameters, click _APPLY_. The filtering will take a little while. 

* In the next window, name the dataset as subXX_filt, and save it with the same filename in the Filtered folder.

![image](https://user-images.githubusercontent.com/77683517/212361325-1ef3acc2-771e-425d-a0f8-235881e6f37d.png)
  

# 3. Manual rejection

* Go to _Plot > Channel data (scroll)_. The plot should look like this:

![image](https://user-images.githubusercontent.com/77683517/212362159-71a808e0-8b98-487d-b413-2975bba0306d.png)

* You can change the amplitude scale at the bottom right of the window. Put it to 100.

In this step, you will manually remove non-important and noisy data. To do that, you can start by clicking anywhere on the plot, at the time point where you want to start deleting. As you move your mouse, the region you encompass will be highlighted in green. Click once more to stop highlighting. The region that you have highlighted is then marked for rejection, which will be done if you click on "REJECT". You can highlight as many regions as you want before clicking on reject. To scroll through the data, you can use the arrows and time input box at the bottom left of the window.

**IMPORTANT:** Manual rejection is only made to clean up the really noisy data to facilitate the ICA step that comes afterwards. A more fine-grained, automatic artifact rejection will be performed at a later stage. Do not be too conservative - only reject large noise patches such as motor movements, long drifts, large voltage changes, really odd electrode behavior, and big alpha waves. DO NOT remove artifacts related to eye movement and blinks unless they are very irregular (e.g., 3 blinks at a time). Eye artifacts will be corrected at the ICA step.

* In a first step, choose a large time range display (100s) by going to _Settings > Time range to display_.
* Delete the initial part of the data (setup and practice), breaks between blocks, and the final part of the data after the last event. 
* Click on REJECT. This will prompt you to name the new dataset. Rename it as subXX_MR, but you don't need to save the file to a folder yet.

* Re-open _Plot > Channel data (scroll)_

* Go to _Display > Remove DC offset_ (after clicking it will read _Do not remove DC offset_).

* In _Settings > Time range to display_, chose a time range between 5s and 15s depending on your comfort reading. I prefer 15 as it is faster to go through. Whatever you choose, I recommend you keep the same time range for all your subjects to be consistent in your rejection strategy.

* Remove overly noisy data as described above. If a single channel is too noisy:
   * For 2 minutes or less, reject the entire segment.
   * For more than 2 minutes, leave it as is and make a note of the channel. It will have to be removed from ICA and interpolated later.

* Once you have gone through the whole dataset, Click on _REJECT_ and save the file as subXX_MR.set in the Manual Rejection folder.


# 4. ICA (_ICA)

ICA (Independent Component Analysis) allows you to correct artifacts without deleting data. The artifacts we are interested in removing are mostly ocular artifacts, although regular artifacts such as heartbeat may also be removed if they appear. 
What ICA does is parse the EEG data and try to decompose it into "components" that are most independent from each other. Because ocular artifacts such as blinks and linear movements are very regular and highly independent from the rest of the data ( they are not related to brain activity), they are easy to find using ICA. Once we find the components that represent these artifacts, we can remove these components and "recompose" the data without them. This way, we get rid of artifacts without altering the information that we are really interested in.

* Go to _Tools > Decompose data by ICA_. The following box will appear.

![image](https://user-images.githubusercontent.com/77683517/212371032-805595ba-5588-4c70-97ed-06c38ddca0ca.png)

* If excessive noise is present throughout all experiment in any nonfrontal channel nor in TP9 or TP10, it can be masked from the ICA using the _…channels_ button so that it will not contribute to the ICA step. avoid doing it unless really unclear data are present.

*  Leave everything as it is and click OK. ICA will take several hours to complete. 

After the ICA is done, go to _Edit>Dataset_ info and change the dataset name to subXX_ICA, then save it with the same name ( EEGLAB > File > Save current dataset as) in the “ICA” folder.


# 5. Remove components using ICA (_removed)

* Go to _Tools > Reject data using ICA > Reject components by map_. There are 66 components (as many as there are channels), but the ones we are interested in will likely be among the first ones, so we can just check the first few. In Components to plot, select 1:15 and click OK.

* You will see a list of topographic maps, as shown below:

[INSERT IMAGE]

* You can click on any component to see a bigger map, along with a temporal and a spectral plot. 
   * Eye blinks will usually show as red patches in the front of the scalp, with very short and clearly bounded activity in the temporal plot, and a single peak in the spectral plot.
   * Horizontal eye movements will also show as patches in the front of the scalp, but with a dual red-blue, left-right pattern. Temporally, the are also clearly bounded but a little longer than blinks.
   * Heartbeat is more rare, and will be seen at the mastoids (if the mastoid electrode was placed just above the vein). Don't bother looking for it, but if you see a clear component, consider rejecting it.
   * Most other components will be complex and noisy. NEVER REJECT a component unless you are absolutely sure of what it represent. If you have a doubt, you should just leave the component. If there is noise, the automatic artifact rejection will delete the segment afterwards - it's better than you altering potentially important data. 

* Select the Components to Reject by clicking on _Accept_ in each individual component (the components are then marked for Rejection) and then click on OK in the window with all the components.  

* Go to _Tools > Remove Components_ , be sure that the lower box is empty:

![image](https://user-images.githubusercontent.com/77683517/212374722-ff12c0ec-9ea3-49b3-b37b-97a20d715b7d.png)

* Before accepting the removal, inspect the data by clicking _Plot single trials_. You will see the new data in red over the old data in black. The data should overlap as much as possible except during blinks and eye movements, where the EOGS and frontal electrodes should now be flattened:

![image](https://user-images.githubusercontent.com/77683517/212375242-8ad4742e-b549-4985-8077-4752e47fc24a.png)

If that's the case, you have successfully removed ocular artifacts. You can close the plot and accept the removal. A window will prompt you to _Save as…_  Name it as subXX_removed and save it in the folder “Removed Components” with the same filename.


# 6. Re-reference A (_FCz)

In the next two steps we need to change the reference channels. The on-line reference was FCz, but as a central channel it is useful to have it in our data. So we need to add it back to the data, and then re-reference using the two mastoids (TP9 and TP10).

* Go to _Edit > Channel Locations_

* Scroll up to 66 under _Channel Number_

* Click on _Append Channel_ 

* Write on the very first box “FCz” 

* Click on _Look up locs_ (this action will fill the other boxes with values), press OK 

![image](https://user-images.githubusercontent.com/77683517/212413136-bf591552-a638-4e19-b25c-d1a45361bac3.png)

* Then click on _Set reference_ and write in the first box “1:66” and in the second box “FCz”, click OK and then Click OK in the main window.

![image](https://user-images.githubusercontent.com/77683517/212413220-954f3004-19da-4de2-8bbb-6b973b0e39d0.png)

*After that, go to _Tools > Re-reference_. Check the box with _Compute average reference_ and click on _Add current reference channel back to the data_. Click Ok and save it in the folder FCz as subXX_FCz.

![image](https://user-images.githubusercontent.com/77683517/212413326-260f5bea-8086-4ed3-9d31-6808c06d7998.png)


# 7. Re-reference B (_TP9TP10) 

* After that, go again to _Tools > Re-reference_.  

* Check the box with _Re-reference data to channels_ and choose TP9(17) and TP10(22).

![image](https://user-images.githubusercontent.com/77683517/212413443-5b791038-37c1-4bfd-b9ee-f79aee4e88d7.png)

* Click Ok and save it as sub_XX_TP9TP10 in the TP9TP10 folder 

* Attention: Matlab shell points an error that removes the ICA weights, but this is normal.  

  > Error: some channels not used for ICA decomposition are used for rereferencing the ICA decomposition has been removed



7.5 Optional Interpolation (if any bad channels)

Interpolation can be done at any point before Artifact detection (step 11), but it is recommended to do here, as the next steps can be done using a script.

* If there is any channel to interpolate, do it as follows:
  * If the channel is noisy for more than 10 minutes, interpolate for the whole dataset
  * If the channel is noisy for less than 10 minutes, you may cut the dataset in two, interpolate the noisy segment, and concatenate the  two segments again.

TODO: details about interpolation


# 8. Create Event List (_elist)

The next step requires you to have a text file that lists all the events codes with their corresponding name.

Here is an example of such a file that you can use as template (simply replace the codes and names with your own experiment codes, keep the formatting): [EVENT_CODES.txt](https://github.com/pell-lab/wiki/files/10415309/EVENT_CODES.txt)

Keep this file in the "Create Event List" folder. It will be the same for all subjects.

* Go to _ERPLAB > Event List > Create EventList_, and press _Continue_   

![image](https://user-images.githubusercontent.com/77683517/212414365-233e7db2-7597-4990-8072-c3e81175ac5c.png)

* Go to _Advanced_

![image](https://user-images.githubusercontent.com/77683517/212414426-f4fbff4b-233c-4e50-b690-3173e66b6cd4.png)

* You should see this window:

![image](https://user-images.githubusercontent.com/77683517/212415624-aeb59d0f-e827-4d1a-adcd-295bd0f80e77.png)

* Verify you have the file mentioned above under Equation List, or load it if it is not there.
* Change TextFile name corresponding to the correct subject (subXX_elist) under _Write EVENTLIST to_ and put it in the folder Create EventList
*  Click _Apply_
* Click _Continue as is_

* Do not forget to click on _Numeric Codes_ in the appropriate window and click _Apply_

![image](https://user-images.githubusercontent.com/77683517/212416621-9127a493-e790-4662-aa78-551d9f005cad.png)

Name the resulting dataset as subXX_elist and save with the same filename in the folder Create Event List


# Final steps - Automatized

The final steps can be automatized using a matlab script.

You need to create the following folders:

9. Bins

10. Epoched (In many cases we create 10A and 10B with two different epoch lengths)

11. Artifact Detection

12. Average

In step 9, we will assign event into bins that will be then used when averaging. You can create as many bins as you want, to regroup different events together (e.g., all utterance onsets, manipulated words from all female speakers, or offsets of every ironic criticisms, etc). To do this, you need another text file in which you specify each bin, and all the event codes that you will put into that bin. You can use the following file as template: [Bin_assign_CESC.txt](https://github.com/pell-lab/wiki/files/10415386/Bin_assign_CESC.txt). Make sure this file is in your "9. Bins" folder.

Step 10 epochs the data, which means that for each event, it will take a chunk of a specified length starting at that that event. Usually, we use a 200ms pre- baseline (i.e., the epoch actually includes 200ms before the event), and 800 or 1200ms-long epochs.

Step 11 is an automatic artifact detection. Using a moving window, it will mark any bit of data that shows too much voltage change between two windows (usually 100microvolts). If an epoch contains such a change, it will be removed entirely from further analysis. The script (see below) also outputs a file with all the information about how much rejection was done, which can be used for diagnosis and rejecting subjects if needed.

Step 12 averages every event within each bin, to create an ERP.

This [matlab script](https://mcgill.sharepoint.com/:u:/r/sites/NeuropragmaticsandEmotionLab_Group/Shared%20Documents/Resources/EEG%20Studies/Toolbox%20for%20EEG%20Preprocessing/CESC_Auto_preprocessing.m?csf=1&web=1&e=8AnTBl) goes through all of these steps automatically for all your subjects.

**IMPORTANT:** This script was created for a specific experiment. To adapt it to your own, make sure to go carefully through the code and change the folder paths and filenames at each step! I recommend trying it out on one or two subjects before running it for all subjects.


# Grand Average

Once you have an average file for each subject, you can create a Grand Average (in the ERPlab drop-down menu) of all the erpsets.
Then you can start looking at your data!

* _ERPlab > Plot ERP waveforms_

* Select the bins you want to visualize (I recommend not visualizing more than 4 at a time, maybe 8 if you are courageous but it can get very messy)
* Choose topographic display to have each electrode shown as they would be on the cap rather than in a list.

* Enjoy the thrill of finally seeing your data!



 