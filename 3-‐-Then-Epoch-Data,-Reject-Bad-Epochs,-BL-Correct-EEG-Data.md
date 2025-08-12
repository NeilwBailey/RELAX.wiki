Once you have cleaned the EEG data, you can epoch the data (either around your triggers, or into set time periods if resting-state data were recorded). Typically, these epochs are checked for any final outliers (which might reflect inadequately cleaned artifacts in those epochs), and epochs containing outlying data are removed. Then if the data are stimulus or response locked data, the epochs are baseline corrected (to a period shortly before the stimulus or response), which removes the remaining influence of any voltage offsets from the epochs (helpful when computing event-related potentials, which can be adversely affected by severe voltage drift that lasts across the entire epoch, an issue that is alleviated by baseline correction).

As with the data preprocessing step, RELAX has a number of parameters that can be set when epoching the data:

![RELAX_epoching_parameter_setting_image](https://github.com/user-attachments/assets/bc6c1a0e-9870-4ec3-b25c-56bc2c06287b)

### Data folder:
Specify the folder where your cleaned data is saved. RELAX will load this data for epoching.

### Data organisation format:
Set here whether all data are contained in a single folder (if so, set the previous Data Folder setting to the data containing the cleaned data), or whether data are in BIDS format (a sub-folder for each participant). If data are in BIDS format, RELAX assumes that additional subfolders exist for the cleaned data (a subfolder called "RELAXProcessed" and "Cleaned_Data"), and that cleaned files have the suffix "_RELAX.set" at the end. So if you epoch your BIDS formatted data from the GUI, it will need to have been cleaned by RELAX and in this format. If not, you can adjust the RELAX_EPOCH_CLEAN_DATA_FOR_ANALYSIS.m function to suit your data format, and epoch your data from that code.

### Interpolate rejected electrodes:
RELAX took a record of the electrodes that it deleted during cleaning (because these electrodes showed extreme outlying data for more than the threshold you selected). Set this option to yes to interpolate the electrodes back into the data (most analysis methods that include all electrodes require that all participants have the same number of electrodes, so this can be important).

### Data type:
Select if your data was from a task, or just while participants were at rest (this determines how the epoching is performed).

### If resting data, how long between inserted triggers?
This will tell RELAX how many seconds of data between each trigger that it inserts into the resting data, triggers which RELAX will epoch around. If this is set as less than the epoch length, your epochs will contain an overlap. For example, setting a trigger to be inserted every 3.5 seconds, then setting the epochs to be extracted from -2.5 to +2.5 seconds around the triggers will split your data into 5 second epochs, with each epoch having a 1.5 second overlap with the epochs on either side, and 2 unique seconds in the middle of the epoch. This is useful if you are using an analysis method that requires a buffer period to prevent edge effects from confounding your analyses. For example, some frequency power methods require buffer periods in this way (e.g., wavelet-based analyses). The epoch overlaps provide space for your analysis to be protected from the edge effects, and the unique 2 seconds in the middle of the epoch will mean you're not inflating the effect of each epoch's data on the overall estimate by calculating it multiple times for each epoch.

### Triggers to epoch around
If you have data recorded during a behavioural/cognitive task, you will hopefully have triggers embedded into your data. Insert the trigger labels here and data will be epoched around these labels.

### Period to epoch:
Set the time period around the trigger to epoch in seconds (-0.5 to 1 seconds around triggers for studies of ERPs is typical. Longer periods can be important if computing power in lower frequencies or performing connectivity analyses).

### Delete other triggers? (necessary for regression BL method)
Set this to yes to delete all triggers other than those you have listed in the previous option. If you are using RELAX's regression baseline correction approach, this is necessary for valid function.

### Baseline (BL) correction method:
You can select the regression baseline correction method here (recommended). This method removes the influence of the mean baseline period by regressing it out of the data (explained in Alday, P. M. (2019). How much baseline correction do we need in ERP research? Extended GLM model can replace baseline correction while lifting its limits. Psychophysiology, 56(12), e13451). 

You can also choose no baseline subtraction (this might be used when no voltage drift is expected, for example if you have high-pass filtered the data at 1Hz).

You can also choose a traditional subtraction baseline correction method (where the mean voltage from the baseline period from each electrode is subtracted from the voltage at all points in the active period). However, subtraction baseline correction transposes the inverse of the baseline topography into the active period, and in our experience can either create false positives or false negatives, and as such this is not recommended.

### Baseline correction window:
The specific baseline period you want to average across and remove the influence of in the active period in the data. Note that this is set in milliseconds, unlike the epoch length option earlier. It is also important to note that this entire window must be within the time periods available in your epoch, otherwise the baseline correction will replace all of your data with NaNs.

### Regression BL correction design:
Number of within subject factors in your experimental design, required if you are using the regression BL method (you can ignore these settings if you are using subtraction BL correction). For example, in our study we had participants complete an emotional Go Nogo task. So this design has two factors: Factor 1: Go vs Nogo. Factor 2: happy vs sad. As such, we would specify "2" in this box.

If participants had just performed a Go Nogo task, it would be a single factor: Go vs Nogo. As such, we would specify "1" in this box.

Alternatively, it could be a simple response task, where participants heard just a single tone, and pressed a button in response to that tone (with comparisons only made between groups). In this case, we would specify "0" in this box (no factors).

Note that for more than 2 levels at any factor, or for more complicated designs than 2 x 2 (for example, 2 x 2 x 2 designs), mixed linear modelling should be used to baseline correct the data instead of regressions. This approach is not available in RELAX (or in any EEGLAB / MATLAB functions as far as we are aware). Alday (2019) does report the implementation of this approach, coded in Python.

### Triggers to include in F1, L1 and F2, L1:
In these boxes, the user should specify all triggers to include in level 1 of each of the factors. All triggers that are not listed for level 1 will be included in level 2 of that factor. So to achieve an orthogonal 2 x 2 design, with our Go Nogo task, factor 1 level 1 included all the Go triggers (HappyGo and SadGo). That meant that factor 1, level 2 would include all the Nogo trials (HappyNogo, SadNogo). Factor 2 level 1 would include all the happy trials (HappyGo and HappyNogo), which meant that factor 2 would include all the other trials (SadGo and SadNogo). Hopefully it is clear how this will create a 2 x 2 design, with factor 1 having 2 levels (Go vs Nogo), and factor 2 having 2 levels (happy vs sad), and the interaction being testable.

If only 1 factor is used, only include triggers in the box for factor 1. If no factors are used, leave these boxes blank.

Including the triggers in the regression design allows the regression to subtract the influence of the mean baseline period from the variability of the active data, while preserving the influence of the different conditions within the experimental design. Best of all, this method does not transpose the inverse of the topography from the baseline period onto the active period (as is the case for subtraction BL correction).

### Epoch rejection thresholds
These parameters can be set to reject epochs that show outlier distributions, kurtosis, or absolute voltages even after the data has been cleaned. Note that we wonder if the absolute voltage threshold of 60 microvolts might be too stringent (perhaps catching some alpha activity), and suggest that perhaps 80 microvolts would be better.

Also note that you can select whether to reject epochs that are still contaminated by muscle here (or not), and select the slope threshold. If you are performing a study where it is vital to exclude muscle activity (for example, looking at gamma oscillations), then this might be important. Otherwise, it might be worth checking how severe the muscle artifacts are from the cleaning metrics provided by the preprocessing function. If they are not severe, it might be better not to risk deleting useful data.

### Reject blink or eye movement contaminated epochs?
If you have kept EOG electrodes in the "Electrodes to keep but not clean" setting within RELAX's cleaning step, you can set this to "yes" and list the HEOG electrodes (as they are labelled in your chanlocs variable in your initial data), a single VEOG electrode. You can set the time window within which to detect eye movements, and set the rejection thresholds for the HEOG and VEOG electrodes separately. For the HEOG rejection threshold, the difference between the two HEOG electrodes is first computed, and that difference is assessed for whether it exceeds the rejection threshold. To test for eye movements, the step-function approach described by Luck (2014 - An introduction to the event-related potential technique) is implemented. This function compares the mean of the preceding 100ms to the mean of the next 100ms for each timepoint, and rejects epochs if the amplitude difference between these means exceeds the thresholds set by the user (using the step function in this way helps reduce the influence of noise in the EOG electrodes). For the users reference, apparently an HEOG difference value of 16 µV reflects 1 degree of horizontal eye movement, so a common HEOG rejection threshold is 32 µV. 

### Output files
The epoching step of RELAX outputs epoched files that are ready for analysis.

It also outputs a graph of the logged median voltage shift across all epochs for each participant, with outlier boundaries marked. This is useful to inspect, as it can indicate a file that might have contained no useful data (it caught the one file that only had corrupted data in our test runs).

Lastly, it outputs the following files:

1) EpochRejections (data on how many epochs were rejected out of the total epochs, which should be reported in manuscripts).
2) OutlierParticipantsToManuallyCheck (this is a list of which participants show logged median voltages that are outliers compared to the other participants. It is worth inspecting these files in case they show corrupted data that should be excluded).
3) RELAX_epoching_cfg (these are the settings you used to process these files).

Note that similar to the Preprocessing step, if you run RELAX twice, and have changed some of the parameter settings between runs, RELAX can throw an error when saving these files. We recommend using different folders for runs of RELAX with different parameter settings.
