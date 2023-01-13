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




 

 





