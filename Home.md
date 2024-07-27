### RELAX (The Reduction of Electroencephalographic Artifacts)

RELAX is an EEG artifact reduction toolbox. It cleans eye blinks and movements, muscle activity, and all other types of artifacts common in EEG data, and is most appropriate for data recorded at ≥150Hz with ≥32 electrodes.

If you use RELAX in your work, please cite the following manuscripts:

Bailey, N., Biabani, M., Hill, A. T., Miljevic, A., Rogasch, N. C., McQueen, B., Murphy, O.W. & Fitzgerald, P. (2023). Introducing RELAX: An automated pre-processing pipeline for cleaning EEG data - Part 1: Algorithm and application to oscillations. Clinical Neurophysiology.

Bailey, N., Hill, A. T., Biabani, M., Murphy, O. W., Rogasch, N. C., McQueen, B., Miljevic, A. & Fitzgerald, P. (2023). RELAX part 2: A fully automated EEG data cleaning algorithm that is applicable to Event-Related-Potentials. Clinical Neurophysiology

## New cleaning technique:

Additionally, we have recently published a pre-print that explains and tests a method to target wICA artifact cleaning to specific artifact periods and frequencies (in contrast to applying cleaning to all periods and frequencies, which risks reducing neural signals as well as artifacts). If the targeted wICA method is used, the following pre-print should be cited:

Bailey N.W., Hill A.T., Godfrey K., Perera M.P.N., Rogasch N.C., Fitzgibbon B.M., & Fitzgerald P.B. (2024). EEG is better when cleaning effectively targets artifacts. BioRxiv. https://doi.org/10.1101/2024.06.06.597688

## RELAX-Jr now available for cleaning EEG scans obtained from children:

Finally, Dr Aron Hill has recently adapted RELAX to optimize its application to EEG scans obtained from children. The RELAX-Jr version of RELAX can be downloaded within the EEGLAB plugin manager, or obtained from GitHub: https://github.com/aronthill/RELAX-Jr. If you use RELAX-Jr, the following pre-print should be cited:

Hill AT., Enticott, PG., Fitzgerald, PB., Bailey, NW. RELAX-Jr: An Automated Pre-Processing Pipeline for Developmental EEG Recordings. bioRxiv, 2024.04.02.587846; doi: https://doi.org/10.1101/2024.04.02.587846