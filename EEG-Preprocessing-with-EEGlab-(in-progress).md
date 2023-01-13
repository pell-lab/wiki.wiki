In this page we will see how to pre-process EEG data  using EEGlab. This tutorial assumes that you have raw data from BrainVision Recorder, in a 64-channel electrode set with 2 EOGs. If you have data in another format, the first few steps might be a little different, but the rest should be relatively similar.

For each of the following step, you should create a folder in which the resulting files will be saved (e.g., for step 2. Filtering, have a folder called "2. Filtering" in which you save the filtered datasets from each participant. At each step, datasets will have a new suffix (e.g., _filt) indicating the latest preprocessing step that was conducted.


# 0. Converting to SET files

* In Matlab, load eeglab (type eeglab in your command prompt)

* Go to EEGLAB -> File -> Import data -> Using EEGLAB functions and plugins -> From Brain Vis. Rec. .vhdr file 

* Choose the .vhdr file for your raw data folder [Before that, you might need to open the .vhdr and .vmrk in “Edit with notepad”  and change the name: For .vhdr change DataFile = and MarkerFile= and for .vmrk change DataFile = ] 

* A popup window “Load a Brain Vision Data…” will appear. Do not insert anything. Just click ok. 

* Then another popup window “Dataset info”. Name it based on your naming convention (e.g., subXX - XX beign your subject number)

* Click file> save current dataset and save in the “0. Converted to SET files” folder, this creates a .set file. Name it as sub[subjectnumber] 

All further steps are assumed to occur within “Analysis” folder.
  


# 1. Adding channel locations (_chan)

* Select Edit > Channel locations, which will bring up the window shown here:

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

* Change the name of the dataset to subXX_chan so that you can differentiate between this version and the original version. To do this, select Edit > Dataset info. This will bring up the window shown below, and you should enter subXX_chan in the Dataset name field. Click OK, and then look in the Datasets menu. You should now see that it is named subXX_chan.

![image](https://user-images.githubusercontent.com/77683517/212360242-43b784d7-f360-4c93-a589-8bf21566392e.png)

* You can now save the modified dataset by selecting File > Save current dataset as and save in the folder "1. Locations_added" with the name (subXX_chan.set).
  

# 2. Filtering (_filt)

Now you need to filter the data (remove high- and low-frequency noise)

* Make "subXX_chan" the active Dataset (load it with File > Load existing dataset if necessary).  

* Select ERPLAB > Filter & Frequency Tools > Filters for EEG data. Set the parameters as shown in the screenshot below, selecting a high-pass filter with a cutoff at 0.1 Hz and a low-pass filter with a cutoff at 40 Hz. You should check the boxes for applying the filter to segments defined by boundary events (which you should always check unless you really know what you're doing) and for removing the mean value (which you should always do with DC recordings and which won't hurt for non-DC recordings).  

* Under Roll-off and filter order, put 24 in the first box.

![image](https://user-images.githubusercontent.com/77683517/212361183-11d31ec5-df7e-45bc-928b-6eff59fcc0a2.png)

* Once you've set the parameters, click APPLY. The filtering will take a little while. 

* In the next window, name the dataset as subXX_filt, and save it with the same filename in the Filtered folder.

![image](https://user-images.githubusercontent.com/77683517/212361325-1ef3acc2-771e-425d-a0f8-235881e6f37d.png)
  

# 3. Manual rejection

* Go to Plot > Channel data (scroll). The plot should look like this:

![image](https://user-images.githubusercontent.com/77683517/212362159-71a808e0-8b98-487d-b413-2975bba0306d.png)

* You can change the amplitude scale at the bottom right of the window. Put it to 100.

In this step, you will manually remove non-important and noisy data. To do that, you can start by clicking anywhere on the plot, at the time point where you want to start deleting. As you move your mouse, the region you encompass will be highlighted in green. Click once more to stop highlighting. The region that you have highlighted is then marked for rejection, which will be done if you click on "REJECT". You can highlight as many regions as you want before clicking on reject. To scroll through the data, you can use the arrows and time input box at the bottom left of the window.

**IMPORTANT:** Manual rejection is only made to clean up the really noisy data to facilitate the ICA step that comes afterwards. A more fine-grained, automatic artifact rejection will be performed at a later stage. Do not be too conservative - only reject large noise patches such as motor movements, long drifts, and big alpha waves. DO NOT remove artifacts related to eye movement and blinks unless they are very irregular (e.g., 3 blinks at a time). Eye artifacts will be corrected at the ICA step.

* In a first step, choose a large time range display (100s) by going to Settings > Time range to display.
* Delete the initial part of the data (setup and practice), breaks between blocks, and the final part of the data after the last event. 
* Click on REJECT. This will prompt you to name the new dataset. Rename it as subXX_MR, but you don't need to save the file to a folder yet.

* Re-open Plot > Channel data (scroll)

* Go to Display -> Remove DC offset (after clicking it will read Do not remove DC offset).

* In Settings > Time range to display, chose a time range between 5s and 15s depending on your comfort reading. I prefer 15 as it is faster to go through. Whatever you choose, I recommend you keep the same time range for all your subjects to be consistent in your rejection strategy.

* Remove overly noisy data as described above. If a single channel is too noisy:
   * For 2 minutes or less, reject the entire segment.
   * For more than 2 minutes, leave it as is and make a note of the channel. It will have to be removed from ICA and interpolated later.

* Once you have gone through the whole dataset, Click on REJECT and save the file as subXX_MR.set in the Manual Rejection folder.


# 4. ICA (_ICA)

ICA (Independent Component Analysis) allows you to correct artifacts without deleting data. The artifacts we are interested in removing are mostly ocular artifacts, although regular artifacts such as heartbeat may also be removed if they appear. 
What ICA does is parse the EEG data and try to decompose it into "components" that are most independent from each other. Because ocular artifacts such as blinks and linear movements are very regular and highly independent from the rest of the data ( they are not related to brain activity), they are easy to find using ICA. Once we find the components that represent these artifacts, we can remove these components and "recompose" the data without them. This way, we get rid of artifacts without altering the information that we are really interested in.

* Go to Tools > Decompose data by ICA The following box will appear.

![image](https://user-images.githubusercontent.com/77683517/212371032-805595ba-5588-4c70-97ed-06c38ddca0ca.png)

* If excessive noise is present throughout all experiment in any nonfrontal channel nor in TP9 or TP10, it can be masked from the ICA using the “…channels” button so that it will not contribute to the ICA step. avoid doing it unless really unclear data are present.

*  Leave everything as it is and click OK. ICA will take several hours to complete. 

After the ICA is done, go to Edit>Dataset info and change the dataset name to subXX_ICA, then save it with the same name ( EEGLAB > File > Save current dataset as) in the “ICA” folder.


# 5. Remove components using ICA (_removed)

* Go to Tools > Reject data using ICA > Reject components by map. There are 66 components (as many as there are channels), but the ones we are interested in will likely be among the first ones, so we can just check the first few. In Components to plot, select 1:15 and click OK.

* You will see a list of topographic maps, as shown below:

[INSERT IMAGE]

* You can click on any component to see a bigger map, along with a temporal and a spectral plot. 
   * Eye blinks will usually show as red patches in the front of the scalp, with very short and clearly bounded activity in the temporal plot, and a single peak in the spectral plot.
   * Horizontal eye movements will also show as patches in the front of the scalp, but with a dual red-blue, left-right pattern. Temporally, the are also clearly bounded but a little longer than blinks.
   * Heartbeat is more rare, and will be seen at the mastoids (if the mastoid electrode was placed just above the vein). Don't bother looking for it, but if you see a clear component, consider rejecting it.
   * Most other components will be complex and noisy. NEVER REJECT a component unless you are absolutely sure of what it represent. If you have a doubt, you should just leave the component. If there is noise, the automatic artifact rejection will delete the segment afterwards - it's better than you altering potentially important data. 

* Select the Components to Reject by clicking on Accept in each individual component (the components are marked for Rejection) and then you click on OK in the window with all the components.  

* Go to Tools > Remove Components. , be sure that the lower box is empty:

![image](https://user-images.githubusercontent.com/77683517/212374722-ff12c0ec-9ea3-49b3-b37b-97a20d715b7d.png)

* Before accepting the removal, inspect the data by clicking Plot single trials. You will see the new data in red over the old data in black. The data should overlap as much as possible except during blinks and eye movements, where the EOGS and frontal electrodes should now be flattened:

![image](https://user-images.githubusercontent.com/77683517/212375242-8ad4742e-b549-4985-8077-4752e47fc24a.png)

If that's the case, you have successfully removed ocular artifacts. You can close the plot and accept the removal. A window will prompt you to Save as…  Name it as subXX_removed and save it in the folder “Removed Components” with the same filename.

# 6. Re-reference A (_FCz)

TODO
















 

 





