This page contains information on how the results of the LFP time frequency analysis are stored inside the results folder. For an analysis, the results are stored inside a sub-folder named 'lfp_tfa_cfg.version' under the folder 'lfp_tfa_cfg.results_folder'. 

For example if 

    lfp_tfa_cfg.results_folder = 'Y:\Personal\Sarath\Results\LFP_TFA_Results';

and

    lfp_tfa_cfg.version = 'Linus_inactivation';

the results will be stored under the folder **'Y:\Personal\Sarath\Results\LFP_TFA_Results\Linus_inactivation'**

This folder would contain the following folders and the .mat file

* **Avg_across_sessions** - folder containing the results of grand averaging the LFP analyses across session averages (Each session average is obtained by averaging across sites recorded during that session)
* **Avg_across_sites** - folder containing the results of grand averaging the LFP analyses across site averages (irrespective of the session it comes from)
* **LFP Analysis** - folder containing the results of individual site and session averages of LFP analyses. (Each session average is obtained by averaging across sites recorded during that session)
* **LFP_Noise_Rejection** - folder containing the raw LFP, LFP derivative and power spectrogram for the complete session recorded from individual sites for all sessions being analysed. 
* **Processed LFP** - folder containing the site wise results of LFP data, trial information, and LFP power spectrograms for all the trials. 
* **lfp_tfa_settings_<`lfp_tfa_cfg.version`>.m** - A .mat file which saves the settings used for running the LFP analyses. 