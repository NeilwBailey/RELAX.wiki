RELAX allows you to set a number of parameters for use while cleaning the data.

Please note that the default parameters were rigorously tested in our studies of RELAX's EEG cleaning performance, and determined to be optimal for the widest range of applications. Unless you have a specific justification for using other settings, we recommend using the default parameters.

The image below depicts the parameter setting window available prior to running RELAX, with an explanation for each of the parameters provided below:

![image](https://user-images.githubusercontent.com/26864768/159115351-c96b3c07-d31a-4567-9bd9-2615f6bf35e3.png)

### Raw Data Folder 
here you should specify the folder where the raw data you want to clean is located. RELAX will clean the files within this folder (as long as they are EEGLAB formatted files - .set). Note that if you need to recode stimuli or response triggers (for example, changing the trigger to specify whether the response was correct or not), you should perform this recoding before cleaning the data with RELAX (RELAX removes extreme outlying periods from the data, so recoding the triggers after cleaning with RELAX may lead to inaccuracies).

### File to Clean
if you would like to clean only one file, specify the file name (including the .set) here. Otherwise, RELAX will clean multiple files.

### Cap Location File
here you should specify the file that contains the EEG coordinates that match your EEG cap.

### Electrodes to Exclude
EEG data is commonly recorded with extra electrodes (for example blink electrodes, mastoid electrodes, ECG electrodes). Here you should list the electrodes that you do not want to include in the cleaning. Note that RELAX was not designed to include eye electrodes or ECG electrodes, so these should be removed. Mastoid / earlobe electrodes were also not included when RELAX was designed. We note that ICLabel was not trained on data that included mastoid / earlobe electrodes, so while we suspect RELAX would cope with these electrodes, it may reduce performance, and we recommend removing all but scalp electrodes unless necessary.



