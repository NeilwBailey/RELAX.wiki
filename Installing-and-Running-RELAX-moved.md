### Installing RELAX

RELAX can be installed by downloading the .zip file from the GitHub release, then unzipping this file into your EEGLAB plugins folder (eg. D:\Data_Analysis\Analysis_Tools_and_Software\eeglab_2021_1\plugins). Alternatively, RELAX can be installed from the EEGLAB manage extensions menu (File > Manage EEGLAB extensions > search for RELAX).

Once RELAX is in the EEGLAB plugins folder, you should be able to access the RELAX functions from the EEGLAB menu as per the image below:

![RELAX_Menu_Location](https://user-images.githubusercontent.com/26864768/159115821-2aa6f369-93ed-4013-af28-8226e41ac657.jpg)

There are two main functions in the RELAX toolbox:

### Preprocess EEG data
This cleans your EEG data of artifacts, using an extreme artifact rejection step, then Multiple Wiener Filters and wavelet enhanced Independent Component Analysis.

### Epoch Data, Reject Bad Epochs and BL Correct EEG Data
Once your data has been cleaned, this step allows you to epoch the EEG data into segments surrounding your triggers, to reject EEG epochs that seem to still contain artifacts or unusual data even after cleaning, and to baseline correct your EEG epochs to remove any remaining influence of voltage drift. Note that we recommend the regression baseline correction method, as the subtraction baseline correction method has been shown to transpose the inverse of the baseline topography into the active period, invalidating it's use (for a full explanation, see Alday, P. M. (2019). How much baseline correction do we need in ERP research? Extended GLM model can replace baseline correction while lifting its limits. Psychophysiology, 56(12), e13451).

