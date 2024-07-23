### Installing RELAX

RELAX can be installed by downloading the .zip file from the GitHub release, then unzipping this file into your EEGLAB plugins folder (eg. D:\Data_Analysis\Analysis_Tools_and_Software\eeglab_2024_1\plugins). Alternatively, RELAX can be installed from the EEGLAB manage extensions menu (File > Manage EEGLAB extensions > search for RELAX).

### Installing Dependencies

You will also need to install a few necessary dependencies to allow RELAX to work:

1) EEGLAB (RELAX runs within this toolbox): https://sccn.ucsd.edu/eeglab/index.php
2) The PREP pipeline: Install via the EEGLAB extension menu, or download from http://vislab.github.io/EEG-Clean-Tools/ and unzip into your EEGLAB plugins folder.
3) Fieldtrip: install via the EEGLAB extension menu (the lite version is fine), or from https://www.fieldtriptoolbox.org/ and unzip into your EEGLAB plugins folder.
4) MATLAB's wavelet toolbox, signal processing toolbox, and statistics and machine learning toolbox, which can be installed from within MATLAB by clicking the "Add-ons" button in the toolbar at the top of the window, and searching for "wavelet toolbox", "signal processing toolbox", and "statistics and machine learning toolbox" in the search bar of the Add-On explorer window that pops up. Additionally, I have recently been informed that some of the bad electrode and bad epoch rejection steps may not be implemented if the image processing toolbox is not installed (potentially the extreme muscle activity and extreme drift detections are not implemented). I haven't been able to confirm this yet, but if you get a message that the image processing toolbox isn't installed, then it may be that these steps aren't being implemented. You can solve this issue by installing the image processing toolbox. 

And a few other dependencies to implement RELAX as described in our study:

1) The MWF Toolbox: https://github.com/exporl/mwf-artifact-removal. Download the zip from the master branch (rather than the release) and unzip into your EEGLAB plugins folder (you can use RELAX without installing this toolbox if you do not wish to use Multiple Wiener Filtering to clean your data). _**If you are implementing MWF cleaning using RELAX_2.0.0, then ensure you have the most recent version of the MWF toolbox (which was updated on the 11th of June, 2024)**_.
2) Extended-infomax comes with the latest versions of EEGLAB, and PICARD can be easily installed from EEGLAB's extension menu. Both seem to be effective ICA algorithms to use with RELAX (I use PICARD as my default now, as it's faster than extended-infomax and performs similarly). However, if you want to use a specific ICA algorithm, then install FastICA, AMICA, or cudaICA. FastICA is fast and our study showed it to still be effective. It can be downloaded from: http://research.ics.aalto.fi/ica/fastica/code/dlcode.shtml and should be unzipped into your EEGLAB plugins folder. AMICA is slow, but previous research has demonstrated it to be more effective at detecting dipolar independent components than other ICA methods. Our research did not show it was advantageous to use for cleaning however. If you want to use AMICA, you can install it from the EEGLAB extension menu. cudaICA is a very fast version of the extended infomax ICA algorithm. We found it to be the best performer out of the ICA algorithms (but have not tested it against PICARD). However, it can be difficult to install and requires an NVidia graphics card. Instructions for installing it can be found at: https://sccn.ucsd.edu/wiki/Makoto%27s_useful_EEGLAB_code. You can use RELAX without installing any of these algorithms if you do not wish to use wICA or ICA to clean your data, or if you are happy to use another ICA algorithm (extended-infomax is available without installing any additional algorithms. This algorithm is equivalent to cudaICA, but is slow to run).
4) ICLabel, which can be installed via EEGLAB by clicking the following: "File" > "Manage EEGLAB Extensions"
5) Optionally, you can install icablinkmetrics, which we found in our recent pre-print to improve ICA blink component detection when implemented in combination with ICLabel. It can be obtained via the EEGLAB plugins manager, or from: https://github.com/mattpontifex/icablinkmetrics (unzip the file into your EEGLAB plugins folder). If you have this installed, it will be implemented automatically, using the first electrode from your "blink electrode" list as a comparison signal to determine the blink artifact components.

### Running RELAX

Once RELAX is in the EEGLAB plugins folder, you should be able to access the RELAX functions from the EEGLAB menu as per the image below. If you are interested in using the code directly rather than the GUI, the parameters to run RELAX can be set from the "RELAX_SET_PARAMETERS_AND_RUN.m" script, which implements the "RELAX_Wrapper.m" function (where each of the cleaning functions that RELAX utilizes are called - this function can be explored if users are interested in understanding how RELAX works "under the hood").

![RELAX_Menu_Location](https://user-images.githubusercontent.com/26864768/159115821-2aa6f369-93ed-4013-af28-8226e41ac657.jpg)

There are two main functions in the RELAX toolbox:

### Preprocess EEG data
This cleans your EEG data of artifacts, using an extreme artifact rejection step, then one (or multiple combinations of) the following: Multi-channel Wiener Filters / targeted wavelet enhanced Independent Component Analysis (targeted wICA) / non-targeted wICA / ICA subtraction.

### Epoch Data, Reject Bad Epochs and BL Correct EEG Data
Once your data has been cleaned, this step allows you to epoch the EEG data into segments surrounding your triggers, to reject EEG epochs that seem to still contain artifacts or unusual data even after cleaning, and to baseline correct your EEG epochs to remove any remaining influence of voltage drift. Note that we recommend the regression baseline correction method, as the subtraction baseline correction method has been shown to transpose baseline differences into the active period of interest, and to transpose the inverse of the baseline topography into the active period, making baseline subtraction a non-optimal approach (for a full explanation, see Alday, P. M. (2019), How much baseline correction do we need in ERP research? Extended GLM model can replace baseline correction while lifting its limits. Psychophysiology, 56(12), e13451). 

If users are interested in running the epoching step from code rather than the GUI, the script to open is: "RELAX_EPOCH_CLEAN_DATA_FOR_ANALYSIS.m".