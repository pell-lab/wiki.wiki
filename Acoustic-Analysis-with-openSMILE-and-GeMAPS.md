# What are openSMILE and GeMAPS?

openSMILE is an open-source software for acoustic feature extraction: https://www.audeering.com/research/opensmile/

GeMAPS is the Geneva Minimalistic Acoustic Parameter set. It is a baseline set of affect-related acoustic features that can be used for our acoustic analysis, and is available through openSMILE.

You can find the corresponding paper [here](https://github.com/pell-lab/wiki/files/10415658/eyben-preprinttaffc-2015.pdf)

<div class="csl-entry">Eyben, F., Scherer, K. R., Schuller, W., Sundberg, J., Andr, E., Busso, C., Devillers, L. Y., Epps, J., Laukka, P., Narayanan, S. S., &#38; Truong, K. P. (2016). The Geneva Minimalistic Acoustic Parameter Set (GeMAPS) for Voice Research and Affective Computing. <i>IEEE TRANSACTIONS ON AFFECTIVE COMPUTING</i>, <i>7</i>(2). https://doi.org/10.1109/TAFFC.2015.2457417</div>


# Download openSMILE

Download the software here: https://github.com/audeering/opensmile/releases/tag/v3.0.0

Unzip the folder

Add the \bin subfolder to your path:
* Type environment in your windows search bar, and click on _Edit the environment variables_ and then on _Environment variables..._
* Under _System variables_, select _Path_ and click _Edit_
* Click _New_ and enter the full path of the \bin folder (e.g. C:\Pelllab\Desktop\opensmile-3.0-win-x64\bin\)
* Save


# Extract GeMAPs features using openSMILE

Create a folder in which you have all of your .wav sound files (e.g., myDIR)

openSMILE does not have an inteface, everything is done through the command prompt. Open the commant prompt.

Type: `cd myDIR`, replacing myDIR with your folder's path.

This will tell Windows to move to that folder.

Then you should type something like this:
`for %i in (*.wav) do SMILExtract -C C:\Pelllab\Desktop\opensmile-3.0-win-x64\config\v01b\GeMAPSv01b.conf -I %i -csvoutput myresults.csv`

Let's decompose:

 `for %i in (*.wav)` iterates through each .wav file in the folder

`do SMILExtract -C` is the base openSMILE function that tells openSMILE to extract audio features based on a given feature set

`C:\Pelllab\Desktop\opensmile-3.0-win-x64\config\v01b\GeMAPSv01b.conf` is the path to the feature set, here GeMAPS. Make sure to change it to your own configuration (copy and paste the path of the file in windows).

`-I %i` tells openSMILE to use the current file %i as an input

`-csvoutput myresults.csv` tells openSMILE to write the result into the csv file. For each .wav file, it will append a new line with the acoustic info for that file.

You now have a csv file with all your features, one line for each file. To make sure your know to which file each line corresponds, create another csv file with the file names:

`dir /s *.wav > filenames.txt`

Then merge the two files and you are ready to analyze!

# More

You can use other feature sets than GeMAPS, and do much more than these rough extractions. More info here:
https://audeering.github.io/opensmile/get-started.html#











