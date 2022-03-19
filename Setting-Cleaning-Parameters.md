RELAX allows you to set a number of parameters for use while cleaning the data.

Please note that the default parameters were rigorously tested in our studies of RELAX's EEG cleaning performance, and determined to be optimal for the widest range of applications. Unless you have a specific justification for using other settings, we recommend using the default parameters.

The image below depicts the parameter setting window available prior to running RELAX, with an explanation for each of the parameters provided below:

![image](https://user-images.githubusercontent.com/26864768/159115351-c96b3c07-d31a-4567-9bd9-2615f6bf35e3.png)

### Raw Data Folder 
Here you should specify the folder where the raw data you want to clean is located. RELAX will clean the files within this folder (as long as they are EEGLAB formatted files - .set). Note that if you need to recode stimuli or response triggers (for example, changing the trigger to specify whether the response was correct or not), you should perform this recoding before cleaning the data with RELAX (RELAX removes extreme outlying periods from the data, so recoding the triggers after cleaning with RELAX may lead to inaccuracies).

### File to Clean
If you would like to clean only one file, specify the file name (including the .set) here. Otherwise, RELAX will clean multiple files.

### Cap Location File
Here you should specify the file that contains the EEG coordinates that match your EEG cap.

### Electrodes to Exclude
EEG data is commonly recorded with extra electrodes (for example blink electrodes, mastoid electrodes, ECG electrodes). Here you should list the electrodes that you do not want to include in the cleaning. Note that RELAX was not designed to include eye electrodes or ECG electrodes, so these should be removed. Mastoid / earlobe electrodes were also not included when RELAX was designed. We note that ICLabel was not trained on data that included mastoid / earlobe electrodes, so while we suspect RELAX would cope with these electrodes, it may reduce performance, and we recommend removing all but scalp electrodes unless necessary.

### Bandpass Filter
RELAX uses Butterworth filtering to remove very low and very high frequency voltage shifts. Here you should specify the cutoff frequencies, such that only frequencies between these values are passed through the filter (and frequencies below the lower cutoff and above the upper cutoff are removed). Note that if you are studying event-related potentials (ERPs), it is better to have the lower cutoff at 0.25Hz or lower (as ERPs are influenced by slow wave oscillations below 1Hz). Alternatively, if you are not examining ERPs or oscillations near 1Hz, it is better to have the lower cutoff at 1Hz, as we found that Multiple Wiener Filtering is better at cleaning artifacts with this setting, and previous research has demonstrated that independent component analysis performs better when data is high pass filtered at 1Hz.

### Line Noise Frequency
Specify the frequency at which your power mains oscillates, so this frequency can be filtered out of the data. For example, in Australia the power grid alternates at 50Hz, which often adds an artifact to the data at this frequency, so 50Hz should be specified for removal. In the USA, the power grid alternates at 60Hz, so this frequency should be specified for removal.

### Max Proportion of Electrodes that can be deleted as bad
RELAX removes electrodes if they contain extreme outlying artifacts for more than a certain proportion of the data. However, if you remove too many electrodes from the data, your analysis will be adversely affected. We set a default of removing at most 20% of the total electrodes. However, you can alter this value here.

### Extreme noise proportion electrode deletion threshold
RELAX uses multiple methods to detect extreme artifacts (which suggest that even with cleaning, the neural activity would not be analyzable). These are explained in detail in our publication (and their thresholds are set in a lower section). This setting allows the user to specify what proportion of the total data from each electrode should be marked as an extreme outlier (cumulative across all outlier detection methods) before an electrode is deleted.

### Muscle noise proportion electrode deletion threshold
After the step where electrodes are deleted if they contain too many extreme artifacts, you can also mark electrodes for deletion if more than a certain proportion of the data are contaminated by muscle activity. This can help the Multiple Wiener Filtering (MWF) performance, as MWF performs best if clean periods of the data can be identified (and sometimes with multiple electrodes showing extended periods of muscle activity, clean periods can be difficult to find).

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
The Multiple Wiener Filter (MWF) is a spatial and temporal filter simultaneously. To achieve this, the spatial filter for both the clean and artifact period templates is applied with a temporal delay for X number of consecutive samples, both before and after a specific timepoint. The delay period specifies how many samples (so how many timepoints in your data are taken into account when performing the MWF cleaning). When data is sampled at 1000Hz, a delay period of 8 means that 8ms ahead and 8ms behind of each data point is taken into account when constructing the MWF to clean the data of artifacts.

### Use MWF to clean:
Sets the different types of artifacts to be cleaned with MWF. Note that RELAX was only tested using MWF to clean all three types of artifacts listed here, or with none of these artifacts cleaned (and just relying on wICA to clean the artifacts).

### Clean Artifacts with ICA?
You can set RELAX to perform no independent component analysis (ICA), to subtract artefactual ICA components detected by ICLabel, or to reduce the main signal in the artifact component (which is assumed to reduce the artifact part of the component, but not the neural activity mixed into the component) using wavelet enhanced ICA (wICA).

### ICA Method:
Which ICA algorithm you would like to use if performing ICA. We found the Infomax (using cudaICA) performed the best, but not by much. If cudaICA can be installed, this is probably optimal, but if not, fastica_symm is fast and nearly as good. Instructions for installing cudaICA can be found at: https://sccn.ucsd.edu/wiki/Makoto%27s_useful_EEGLAB_code#By_using_CUDAICA_.2811.2F20.2F2021_updated:_Thank_you_Ugo.2C_Yunhui.2C_and_John.21.29 (warning, this can be difficult).

