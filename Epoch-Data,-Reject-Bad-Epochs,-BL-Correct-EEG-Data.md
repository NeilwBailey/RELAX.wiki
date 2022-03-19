Once you have cleaned the EEG data, you can epoch the data (either around your triggers, or into set time periods if the data is taken from resting participants). Typically, these epochs are checked for any final outliers (which might reflect inadequately cleaned artifacts in those epochs), and these are removed. Then if the data is stimulus or response locked data, the epochs are baseline corrected (to a period shortly before the stimulus or response), which removes the remaining influence of any voltage offsets from the epochs (helpful when computing event-related potentials, which can be adversely affected by severe voltage drift that lasts across the entire epoch, an issue that is alleviated by baseline correction).

As with the data preprocessing step, RELAX has a number of parameters that can be set when epoching the data:

### Cleaned data folder:
Specify the folder where your cleaned data is saved. RELAX will load this data for epoching.

### Interpolate rejected electrodes:
RELAX took a record of the electrodes that it deleted during cleaning (because these electrodes showed extreme outlying data for more than the threshold you selected). Set this option to yes to interpolate the electrodes back into the data (most analysis methods that include all electrodes require that all participants have the same number of electrodes, so this can be important).

### Data type:
Select if your data was from a task, or just while at participants were at rest (this determines how the epoching is performed).

### If resting, how long between inserted triggers?
This will tell RELAX how many seconds of data between each trigger that it inserts into the resting data, triggers which RELAX will epoch around. If this is set as less than the epoch length, your epochs will contain an overlap. For example, setting a trigger to be inserted every 3.5 seconds, then setting the epochs to be extracted from -2.5 to +2.5 seconds around the triggers will split your data into 5 second epochs, with each epoch having a 1.5 second overlap with the epochs on either side, and 2 unique seconds in the middle of the epoch. This is useful if you are using an analysis method that requires a buffer period to prevent edge effects from confounding your analyses. For example, some frequency power methods require buffer periods in this way. The epoch overlaps provide space for your analysis to be protected from the edge effects, and the unique 2 seconds in the middle of the epoch will mean you're not inflating the effect of each epoch's data on the overall estimate by calculating it multiple times for each epoch.

### Triggers to epoch around
If you have cognitive data, you will hopefully have triggers embedded into your data. Insert the trigger labels here, and data will be epoched around these labels.

### Period to epoch:
Set the time period around the trigger to epoch (-0.5 to 1 second around triggers for studies of ERPs is typical. Longer periods can be important if computing power in lower frequencies or performing connectivity analyses).

### Remove other triggers:
Set this to yes to delete all triggers other than those you have listed in the previous option. If you are using RELAX's regression baseline correction approach, this is necessary for valid function.

### Baseline correction method:
You can select the regression baseline correction method here (recommended). This method removes the influence of the mean baseline period by regressing it out of the data (explained in Alday, P. M. (2019). How much baseline correction do we need in ERP research? Extended GLM model can replace baseline correction while lifting its limits. Psychophysiology, 56(12), e13451). 

You can also choose no baseline subtraction (this might be used when no voltage drift is expected, for example if you have high-pass filtered the data at 1Hz).

You can also choose a traditional subtraction baseline correction method (where the mean voltage from the baseline period from each electrode is subtracted from the voltage at all points in the active period). However, subtraction baseline correction transposes the inverse of the baseline topography into the active period, and in our experience can either create false positives or false negatives, and as such this is not recommended.