## Setting Cleaning Parameters

When you select "Preprocess EEG data", RELAX allows you to set a number of parameters for use while cleaning the data.

The original default parameters were extensively tested in our original studies of RELAX's EEG cleaning performance, where we to matched these original defaults to our visual inspections, and found those original defaults to be effective for a wide range of applications. However, since the original publications, we have performed additional tests which suggested that the original default extreme artifact rejection steps are perhaps more aggressive than optimal. As such, we have updated the default settings to apply more moderate (less aggressive) extreme artifact rejections in RELAX-v2.0.0. Having said that, please note that the updated defaults have not been peer reviewed, so users may prefer to use the settings explained in our original (peer reviewed) publications (which were set as the defaults in RELAX v1.1.5).

Additionally, in our original published manuscripts, we suggested MWF_wICA is a good default, with wICA_ICLabel only used if the data are reasonably clean, and many epochs are available. I think now I would reframe that point to say instead that: "wICA_ICLabel is the best default, with MWF_wICA only used in cases where not much data are available, or where data are noisy such that it is likely artifacts could confound results". Our pre-print also suggests that wICA_ICLabel is perhaps also too aggressive (removing neural signal from the data as well as artifacts), so the default recommended by our pre-print is targeted wICA (which is set as the default in RELAX v2.0.0). If users would prefer to be conservative, wICA_ICLabel is still likely a good default (and the targeted wICA has not yet been peer reviewed).

RELAX v2.0.0 is also hard-coded to wait until after MWF cleaning before applying a low pass filter (RELAX v1.1.5 provided the option to low-pass filter before MWF cleaning). Low pass filtering prior to MWF cleaning increases the chance of rank deficiencies (as it likely creates temporal dependencies across timepoints). As such, avoiding low pass filtering before MWF cleaning (and just applying it before wICA cleaning) allows for higher MWF delay periods (we've tested delay periods of up to 30), which should in theory lead to better cleaning performance (however, higher delay periods can require much more processing power, so delay periods of ~16 may be more appropriate).

Also note that you can set these parameters and run RELAX from within a MATLAB script, by opening the template "RELAX_SET_PARAMETERS_AND_RUN.m". This method enables you to access more options in addition to those found in the GUI (this may not be necessary, and is recommended only for individuals who are more experienced with MATLAB and EEG pre-processing).

The image below depicts the parameter setting window available prior to running the default version of RELAX. Below that is an image depicting the parameter setting window available for the beta version of RELAX, which contains a few additional options. Some of these options enable RELAX to clean data with unusual characteristics outside of our test cases (eg. low-pass filtering out alpha before blink detection in case participants have high power alpha in frontal electrodes), some options provide the user with additional options in case they prefer alternative methods (eg. using EEGLAB's filter or zapline plus to remove line noise), and we think some options may improve performance (eg. avoiding the low pass filter prior to the MWF cleaning which allows for higher MWF delay periods, the use of PICARD-O as the ICA algorithm). An explanation for each of the parameters is provided below the images.

### RELAX parameter options:

![RELAX 2 0 0 gui](https://github.com/NeilwBailey/RELAX/assets/26864768/02d33e4b-4faf-44bc-955f-f64fb8509d85)

### Raw Data Folder 
Here you should specify the folder where the raw data you want to clean is located. RELAX will clean the files within this folder (as long as they are EEGLAB formatted files - .set). Note that if you need to recode stimuli or response triggers (for example, changing the trigger to specify whether the response was correct or not), you should perform this recoding before cleaning the data with RELAX (RELAX removes extreme outlying periods from the data, so recoding the triggers after cleaning with RELAX may lead to inaccuracies).

### Cap Location File
Here you should specify the file that contains the EEG coordinates that match your EEG cap. If the correct electrode locations are already in your EEG files, you can leave this blank.

### Files to process:
Set these values as: [X Y], where X = the number of the first file you want to process, and Y = the number of the last file you want to process (in the order that Matlab's directory function will list the files within the specified raw data folder). RELAX will process the files from your data directory, from the first file you list through to the last file you list, and all files between. Also note that if you want to process just one file, you can specify: [7 7] so that RELAX just processes the seventh file (for example).

### Electrodes to Exclude
EEG data are commonly recorded with extra electrodes (for example EOG electrodes, mastoid electrodes, ECG electrodes). Here you should list the electrodes that you do not want to include in the cleaning. Note that RELAX was not designed to include EOG (eye) electrodes or ECG electrodes, so these should be removed. Mastoid / earlobe / nose electrodes were also not included when RELAX was designed. We note that ICLabel was not trained on data that included mastoid / earlobe / nose electrodes, so while we suspect RELAX might cope with these electrodes, it may reduce performance (or will throw an error if you don't have the electrode locations), and we recommend removing all but scalp electrodes unless absolutely necessary.

### Line Noise Frequency
Specify the frequency at which your power mains oscillates, so this frequency can be filtered out of the data (or corrected by zapline plus). For example, in Australia the power grid alternates at 50Hz, which often adds an artifact to the data at this frequency, so 50Hz should be specified for removal. In the USA, the power grid alternates at 60Hz, so this frequency should be specified for removal.

### Downsample data
If you need to downsample the data, you can do so by selecting this option. Downsampling reduces the number of samples per second in the data, which can make processing faster and data files smaller, but can reduce the accuracy of outcomes for some analysis types (although sampling rates of ~250Hz are probably sufficient for most analyses). Select 'yes' to downsample your data, and type in the new sample rate that you would like your data to be downsampled to. Downsampling is applied after low pass filtering (which is important to avoid anti-aliasing artifacts). RELAX automatically enforces low pass filtering prior to downsampling to ensure mistakes are not made here, so data will be low pass filtered before downsampling (and before MWF cleaning if that is applied). Fortunately, downsampling also seems to resolve the rank issues that occur if low pass filtering is applied prior to the MWF cleaning (discussed further below), so this is not an issue.

Note here, however, that if you are using zapline plus to address your 50Hz or 60Hz line noise, downsampling can be applied before zapline plus is applied (which is the method implemented in RELAX).

### Compute cleaning metrics?
Set this to compute metrics (blink amplitude ratio, proportion of data affected by muscle activity and strength of muscle activity, signal to noise ratios and artifact reduction ratios), on either raw data or the cleaned data or both (this adds time to the RELAX algorithm, but not much, and these can be useful to report in your supplementary materials to characterize how your data might have been affected by artifacts or how effective the cleaning was).

### Bandpass Filter
RELAX uses Butterworth filtering (by default) to remove very low and very high frequency voltage shifts. Here you should specify the cutoff frequencies, such that only frequencies between these values are passed through the filter to be included in your cleaned data (and frequencies below the lower cutoff and above the upper cutoff are removed). Note that if you are studying event-related potentials (ERPs), traditional wisdom suggests it is better to have the high pass cutoff at 0.25Hz or lower (as ERPs are influenced by slow wave oscillations below 1Hz). However, our recent pre-print, and also a study by Arnaud Delorme (2023 - https://doi.org/10.1038/s41598-023-27528-0) suggests that ERP effect sizes are actually larger when data are high-pass filtered at 0.5Hz to 1Hz. If you are not examining ERPs or oscillations near 1Hz, it is better to have the high pass cutoff at 1Hz, as we found that Multiple Wiener Filtering is better at cleaning artifacts with this setting, and previous research has demonstrated that independent component analysis (ICA) performs better when data are high pass filtered at 1Hz (Winkler et al., 2015 - https://doi.org/10.1109/embc.2015.7319296).

### Bandpass filter type:
You can select between causal and acausal Butterworth filtering or EEGLAB's default filter. We use acausal Butterworth filtering as a good default. Causal filtering is useful if you are concerned about filter artifacts being spread to timepoints prior to effects of interest. For example, if you are interested in anticipation effects / differences in neural activity that precede stimuli presentation, then an acausal filter might confound your conclusions by spreading filter artifacts from post-stimuli presentation periods to the pre-stimulus presentation period.

### _Low pass filter before MWF?_ (no longer an option)
MWF cleaning uses delay embedded matrices, which allows it to take into account multiple timepoints on either side of each sample when constructing it's artifact and clean data templates. If low pass filtering is applied prior to MWF cleaning, a temporal dependency is created between neighbouring timepoints. This causes eigenvector deficiencies in the MWF cleaning (because the variance between different timepoints is reduced by the filtering, which alters each datapoint using weightings from neighbouring datapoints). In the original version of RELAX, we addressed this by limiting the delay period to 8 (and reducing the delay period if eigenvector deficiencies occurred). However, if you wait to apply low pass filtering until after the MWF cleaning is applied (but still applying the low-pass filtering before the ICA), then delay periods of >25 are possible (depending on computing power). These higher delay periods are likely to lead to better cleaning performance (as demonstrated by Somers et al. 2018, in their original MWF cleaning paper). However, we have not formally tested the point with RELAX.

### Clean line noise with (RELAX_beta only):
You can select between Butterworth filtering or zapline plus (an automated method that combines spectral and spatial filtering, suggested to perform very well, but recommended for use only on data recorded at 250Hz or below).

### Max Proportion of Electrodes that can be deleted as bad
RELAX removes electrodes if they contain extreme outlying artifacts for more than a certain proportion of the data. However, if you remove too many electrodes from the data, your analysis will be adversely affected. We set a default of removing at most 20% of the total electrodes. However, you can alter this value here.

### Extreme noise proportion electrode deletion threshold
RELAX uses multiple methods to detect extreme artifacts (which suggest that even with cleaning, the neural activity would not be analyzable). These are explained in detail in our publication (and a description of each method and the setting of their thresholds is described shortly). This setting allows the user to specify what proportion of the total data from each electrode should be marked as an extreme outlier (cumulative across all outlier detection methods) before an electrode is deleted.

### Muscle noise proportion electrode deletion threshold
After the step where electrodes are deleted if they contain too many extreme artifacts, you can also mark electrodes for deletion if more than a certain proportion of the data are contaminated by muscle activity. This can help the Multiple Wiener Filtering (MWF) performance, as MWF performs best if clean periods of the data can be identified (and sometimes with multiple electrodes showing extended periods of muscle activity, clean periods can be difficult to find). Note that if your data is commonly contaminated by muscle activity, then you may want to increase the muscle exclusion threshold. This will make the MWF and wICA cleaning steps have to do more of the "work" of muscle artifact cleaning, but may be preferable to losing a large number of electrodes for every participant. 

## _Notes on Bad Electrode Deletion_

It is worth noting that if more electrodes are marked as "bad" for deletion than the allowed threshold, only up to the threshold number of electrodes will be deleted. For example, if you have 60 electrodes and have specified a maximum of 20% of electrodes can be deleted, then only the worst 12 electrodes will be deleted, even if RELAX detects that 17 electrodes are bad. The exception to this is that PREP's bad electrode deletion step will still delete more bad electrodes than the threshold. If this has occurred, we recommend excluding this participant entirely. Note also that if the electrode deletion threshold is already met or exceeded, RELAX will not compute any further bad electrode detections. As such, if your electrode deletion threshold is met, there may still be more bad electrodes, even if RELAX has not specified that there are more bad electrodes. 

Having said this, if the electrode deletion threshold is exceeded, it does not necessarily mean the file must be excluded. The default threshold for electrode deletion from the RELAX outlier detection methods or muscle detection method is that 5% of the data is contaminated by outliers or muscle activity exceeding the thresholds set for these methods. If more than 5% of data from a single electrode is contaminated, but the electrode deletion threshold has already been met or exceeded, then the electrode will be kept, and the outlying periods will be deleted in the following steps. So even though the electrode is not removed, the outliers will still be removed (across multiple electrodes, this can lead to significant loss of periods of the data, which is why electrode deletion is preferable if still within the electrode deletion threshold). Similarly, electrodes that are affected by muscle artifact for more than 5% of the data will be kept if the electrode deletion threshold is already met or exceeded. These muscle artifacts might be sufficiently cleaned by the MWF and wICA cleaning steps, so even though the electrode deletion threshold is exceeded, this may not mean that the file should be excluded (note also that if your data is commonly contaminated by muscle activity, then you may want to increase the muscle exclusion threshold). 

In summary, if RELAX recommends more electrodes should be deleted than your electrode rejection threshold, this does not necessarily mean this file should be excluded. Nor does it mean that your cleaned data will still be contaminated with artifacts. It does however indicate that visual inspection of these data files is warranted, and RELAX will prompt you to do so once it has cleaned all the files. The "RELAX_issues_to_check" struct in the MATLAB workspace (which is also saved in your cleaned data folder) provides a list of files that have met or exceeded the electrode rejection threshold (in the column labelled: ElectrodeRejectionRecommendationsMetOrExceededThreshold). We recommend inspecting both the raw and cleaned data before making your decision. If the raw data seems to show noise such that you suspect the MWF and wICA will mostly just be detecting noise components, and thus will be rejecting clean data as well as the noise (because separation of noise and signal is messier when the data is extremely noisy), then the file should be excluded. Similarly, if the cleaned data shows noisy electrodes all the way through (which can't be addressed by excluding epochs prior to analysis), then the file should be excluded from analyses.

### Extreme Outlier Detection Thresholds, applied to each 1s period:

These thresholds are set for RELAX to first check which electrodes should be deleted as bad, then which periods of the data should be rejected as bad.

_Absolute Voltage Shift:_ If the maximum voltage minus the minimum voltage within a 1s period exceeds this value, the 1s period is marked as containing an extreme artifact, and is to be rejected.

_Improbable Voltage Distribution:_ This checks the probability of the distribution of voltages found in the epoch (like a histogram of the frequency of each voltage). If the distribution of voltages is more standard deviations from the mean than the value set here, the 1s period is marked as containing an extreme artifact, and is to be rejected.

_Single Channel Kurtosis:_ Similar to the previous metric, this checks the distribution of voltages found in the epoch (like a histogram of the frequency of each voltage), but instead of looking at the distribution, it checks the kurtosis (how sharp the peak of the bell curve is). If the kurtosis in any single channel is higher than the value set here, the 1s period is marked as containing an extreme artifact, and is to be rejected.

_All Channel Kurtosis:_ Similar to the previous metric, this checks the kurtosis of voltages found in the epoch, but instead of just checking at each single electrode, this threshold checks the distribution across voltage values from all electrodes. If the kurtosis across all electrodes is higher than the value set here, the 1s period is marked as containing an extreme artifact, and is to be rejected.

_MAD from median voltage shift:_ Calculates the Median and the Median Absolute Deviation (MAD) of max - min voltages for each electrode across all epochs. This threshold sets the multiplier of the MAD of the voltage shift within an epoch that an epoch has to be away from the median before being marked as bad.

_MAD from median voltage shift in blink affected epochs:_ The same as above, but this threshold is applied specifically to blink affected epochs. Blinks contain large voltage shifts compared to the typical data, so RELAX does not include blink affected epochs when setting the threshold above (so as to not bias that threshold), and blink affected epochs are tested for extreme outlying data separately. As such, a smaller threshold is used, for example our default is 8. 8 MADs from the median of blink affected epochs is unlikely to be a blink, so should still be rejected as bad.

_Log frequency log power slope for detecting drift threshold:_ EEG data produced by brain activity follows a 1/f distribution (so that lower frequencies produce more power than higher frequencies). Slope values of brain activity typically range from -2.5 to -0.8. A very negative value indicates very high power in the very low frequencies, and minimal power in other frequencies. In our experience, slopes < -4 reflect just voltage drift with no neural activity, so we have set these to be excluded.

### MWF Delay Period
The Multiple Wiener Filter (MWF) is a spatial and temporal filter simultaneously. To achieve this, the spatial filter for both the clean and artifact period templates is applied with a temporal delay for X number of consecutive samples, both before and after a specific timepoint. The delay period specifies how many samples (so how many timepoints in your data are taken into account when performing the MWF cleaning). When data is sampled at 1000Hz, a delay period of 8 means that 8ms ahead and 8ms behind each data point is taken into account when constructing the MWF to clean the data of artifacts. Somers et al., (2018) showed that higher delay periods led to better cleaning performance (although this plateaued when around 40ms of data was taken into account with the delay period).

### Use MWF to clean:
Sets the different types of artifacts to be cleaned with MWF. Note that RELAX was only tested using MWF to clean all three types of artifacts listed here, or with none of these artifacts cleaned (and just relying on wICA to clean the artifacts).

### Clean Artifacts with ICA?
You can set RELAX to perform no independent component analysis (ICA), to subtract artifactual ICA components detected by ICLabel, or to reduce the main signal in the artifact component (which is assumed to reduce the artifact part of the component, but not the neural activity mixed into the component) using wavelet enhanced ICA (wICA). Multiple ICA options are available. 

### ICA Method:
Which ICA algorithm you would like to use if performing ICA. We found the Infomax (using cudaICA) performed the best, but not by much. If cudaICA can be installed, this is probably optimal, but if not, fastica_symm is fast and nearly as good. Instructions for installing cudaICA can be found at: https://sccn.ucsd.edu/wiki/Makoto%27s_useful_EEGLAB_code section 24.3 (warning, this can be difficult). Recent research has also suggested PICARD performs well (Frank et al., 2022), which is available in RELAX_beta.

### Does the data contain blinks?
Sets the likelihood that the data contains blinks. If the data is likely to contain blinks, RELAX will attempt to find and mark them so that outlier detection sections can be adjusted based on the presence of these blinks. If the data is less likely to contain blinks, RELAX will check for them, but will continue with cleaning without marking them if it cannot find them.

### Blink affected electrodes:
Specifies which electrodes will have been affected by blinks. Set frontal electrodes near the eyes here. These electrodes are averaged then voltage deviations in this average exceeding a certain threshold are marked as blinks.

_**Check your data and set the electrode labels here to match your system, otherwise RELAX may not detect the electrodes you are trying to specify.**_ 

### 6Hz low pass filter before blink detection? (RELAX_beta only):
Some researchers have sent us files that contain large alpha oscillations in frontal electrodes. This influences RELAX's setting of the blink detection threshold (which is based on a large voltage deflection compared to the inter-quartile range of the averaged frontal electrodes). As a result, RELAX does not detect blinks in some of these files. A quick and effective fix for this seems to be to low pass filter the data at 6Hz (removing the alpha activity) prior to calculating the blink threshold (this low pass filter is only used to detect the blinks, your output data will still be filtered at your overall settings, eg. 0.25 to 80Hz). Note that the 6Hz low pass filter to detect blinks is only necessary in a small minority of cases, and the default settings work well for the vast majority of files. 

### Left and Right sided HEOG electrodes:
Specifies horizontal eye movement affected electrodes. Specify these in order from most preferred to least preferred. Because these electrodes are also commonly affected by muscle activity, they are more often removed than other electrodes. Specifying a reasonable list of these electrodes allows RELAX to move to using the next electrode on the list if the first electrode in the list is not available. RELAX checks whether voltages at each of these electrodes shifts by X MAD from the median (set below), with voltage shifts in the opposite direction on the opposite side of the head. If this threshold is exceeded for a certain amount of time, the period is marked as containing a horizontal eye movement.

### Log frequency log power slope muscle artifact threshold for MWF cleaning:
If the log frequency log power slope within each 1s period is more positive than this threshold, the 1s period is marked as containing muscle activity to be included in the muscle artifact template for MWF cleaning. -0.59 was the threshold above which almost no data were found from participants who had their scalp paralysed, but considerable data from typical EEG recordings showed slopes above this value (so this threshold may mark some data as containing muscle activity when it does not, but very little, while catching almost all muscle activity). -0.31 was the threshold above which absolutely no data was found from participants who had their scalp paralysed, so using this threshold would mean no false positive marking of muscle activity, but would also likely miss some muscle activity when it was present.

### Max proportion marked as muscle for MWF cleaning:
If more than this proportion of the data is marked as containing muscle activity above the preceding threshold, only the most severely affected data up to this proportion is included as artifact in the MWF cleaning template. This is to ensure the MWF cleaning has enough artifact and clean periods of data to create a robust template. Using a higher value may be desirable to ensure all the muscle is cleaned. However, this runs the risk of cleaning neural data out of the signal as well, if there are patterns of neural activity that are only found in the periods containing muscle activity (since these periods will fall into the MWF artifact mask, and as such will be used as an example of what to clean from the data by the MWF).

### Single electrode drift threshold for MWF cleaning:
When performing the horizontal eye movement and voltage drift cleaning step with the MWF, if data in a 1s period shows a voltage shift of more than this value MAD from the median, it is marked as showing a voltage drift artifact to be cleaned. This may be unlikely to be necessary in data that is high pass filtered at 1Hz.

### Max proportion marked as drift for MWF cleaning:
If more than this proportion of the data is marked as containing voltage drift above the preceding threshold, only the most severely affected data up to this proportion is included as artifact in the MWF cleaning template. This is to ensure the MWF cleaning has enough artifact and clean periods of data to create a robust template. Using a higher value may be desirable to ensure all the drift is cleaned. However, this runs the risk of cleaning neural data out of the signal as well, if there are patterns of neural activity that are only found in the periods containing voltage drift (since these periods will fall into the MWF artifact mask, and as such will be used as an example of what to clean from the data by the MWF). If data contains more than 30% drift, it should perhaps be excluded from analysis in any case.

### Horizontal eye movement threshold for MWF cleaning:
How many MAD from the median in voltage shift should both horizontal eye movement affected electrodes show (in the opposite direction from one another) before these are marked as containing horizontal eye movements.

### Interpolate rejected electrodes back into data after cleaning?:
If you select 'yes' here, the electrodes that were rejected as part of cleaning by RELAX will be interpolated back into the data using spherical spline interpolation before being saved. If you select 'no', the data will be saved without the electrodes that were rejected (you can still apply this rejected electrode interpolation later, for example using RELAX epoching).

### Save intermediate steps
This sets RELAX to save files after the extreme artifact rejection only, or after the first, second, and third round of MWF cleaning. It can be useful to help with debugging if necessary.

### Beta options:

Note that options have only been informally tested, but may provide improved cleaning performance. 

We recommend selecting "no" to the option to low pass filter data before MWF cleaning. Low pass filtering prior to MWF cleaning increases the chance of rank deficiencies (as it likely creates temporal dependencies across timepoints). As such, avoiding low pass filtering before MWF cleaning (and just applying it before wICA cleaning) allows for higher MWF delay periods (we've tested delay periods of up to 30), which should in theory lead to better cleaning performance (however, higher delay periods can require much more processing power, so delay periods of ~16 may be more appropriate).

When data is not low pass filtered prior to MWF cleaning, using EEGLAB's filter is possible without striking rank deficiencies in the MWF cleaning, so we have now provided the option to use EEGLAB's filter instead of Butterworth filtering.

The option to use Zapline Plus rather than Butterworth filtering as a method to address 50 or 60Hz line noise is now available. Zapline Plus seems to be very effective at addressing line noise without removing brain activity around the line noise frequencies. However, note that you used an online notch filter, Zapline Plus is not likely to be appropriate for your data. Also note that the authors of Zapline Plus recommend against it's use with data sampled >250Hz.

### RELAX outputs
RELAX outputs cleaned continuous EEG files that are re-referenced to the robust average (they can be re-referenced to another referencing montage from this point if desired). RELAX also outputs a number of files to the "RELAXProcessed" folder. These include:

1) CleanedMetrics (where your cleaned metrics are stored).
2) ProcessingStatistics_wICA / ProcessingStatistics_ICA (which contains notes about any issues with the ICA, and the proportion of the components defined as artifacts). 
3) ProcessingStatisticsRoundOne to Three (contains notes about the MWF cleaning performance)
4) RawMetrics (if you selected to compute metrics on your raw data, they will be stored here)
5) RELAX_cfg (these are the options you used to process the files)
6) RELAX_issues_to_check (contains a list of issues that infrequently occur when cleaning data with RELAX, usually if the raw data is very noisy. We suggest checking this file and inspecting the raw and cleaned data to see if these issues indicate a file should be excluded)
7) RELAXProcessingExtremeRejectionsAllParticipants (contains a list of the details of the extreme outlying data that was rejected for each participant). 