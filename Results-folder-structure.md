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

# Avg_across_sessions

This folder contains the following sub-folders:

* LFP_Evoked - folder containing the condition-wise evoked LFP averaged across session averages
* LFP_Power - folder containing the condition-wise LFP power spectra averaged across session averages
* LFP_TFR - folder containing the condition-wise LFP power spectrograms averaged across session averages
* LFP-LFP Sync - folder containing the condition-wise LFP-LFP phase sync spectrograms averaged across session averages
* LFP-LFP Syncspectrum - folder containing the condition-wise LFP-LFP phase sync spectra averaged across session averages

## LFP_Evoked

This folder contains the mat file and saved figures for the condition-wise evoked LFP averaged across session averages

The mat file is named **sessions_average_evoked.mat** and contains the following variables:
* sessions_avg

### sessions_avg

A (1xntargets) matlab struct the condition-wise LFP power spectra averaged across multiple session averages

Fields:

* target: the target area of which LFP recordings are used (eg: 'MIP_R', 'MIP_L', etc)
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * avg_across_sessions: nSt x nHS struct (nSt = number of state onsets analysed, nHS = number of hand space conditions) containing LFP spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsites: number of sites in the sessions being averaged
        * nsessions: number of sessions being averages
        * lfp: (nsessions x numtoi) matrix containing evoked LFP average values for each session for the given time period around state onset
        * time: (1xnumtoi) vector containing time period of interest around a state onset
        * hs_label: cell containing hand-space label
        * state: integer ID of the given state
        * state_name: a string indicating name of the state being analysed
        * dimord: order of dimensions for psd
        * mean: (1xnumtoi) vector containing evoked LFP values averaged across sessions
        * error: (1xnumtoi) vector containing evoked LFP error across sessions
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition

## LFP_Power 

This folder contains the mat file and saved figures for the condition-wise LFP power spectra averaged across session averages

The mat file is named **LFP_Power_sessions_avg.mat** and contains the following variables:
* sessions_avg

### sessions_avg

A (1xntargets) matlab struct the condition-wise LFP power spectra averaged across multiple session averages

Fields:

* target: the target area of which LFP recordings are used (eg: 'MIP_R', 'MIP_L', etc)
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * avg_across_sessions: nE x nHS struct (nE = number of epochs analysed, nHS = number of hand space conditions) containing LFP spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsites: number of sites in the sessions being averaged
        * nsessions: number of sessions being averages
        * psd: (nsessions x nfreq) matrix containing mean power spectra values for each session and each frequency of interest
        * freq: (1xnfreq) vector containing frequencies of interest
        * hs_label: cell containing hand-space label
        * dimord: order of dimensions for psd
        * mean: (1xnfreq) vector containing power spectra values averaged across sessions
        * error: (1xnfreq) vector containing power spectra error across sessions

## LFP_TFR

This folder contains the mat file and saved figures for the condition-wise LFP power spectrogram averaged across session averages

The mat file is named **LFP_TFR_sessions_avg.mat** and contains the following variables:
* sessions_avg

### sessions_avg

A (1xntargets) matlab struct the condition-wise LFP power spectrogram averaged across multiple session averages

Fields:

* target: the target area of which LFP recordings are used (eg: 'MIP_R', 'MIP_L', etc)
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * hs_tuned_tfs: nSt x nHS struct (nSt = number of state onsets analysed, nHS = number of hand space conditions) containing LFP spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsessions: number of sessions being averages
        * hs_label: cell containing hand-space label
        * state: integer ID of the given state
        * state_name: a string indicating name of the state being analysed
        * freq: struct containing the average LFP spectrogram for given condition, time period around given state, and given hand-space label. This has the following fields:
            * powspctrm: (nsessionsxnfreqxnumtoi) array with mean power spectrogram (nfreqxnumtoi) for each of the session being analysed
            * time: (1xnumtoi) center of time bins
            * freq: (1xnfreq) center of frequency bins
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition
* difference: (1xnDiffConditions) struct containing the power spectrogram average difference between specified conditions in lfp_tfa_cfg.diff_condition. This struct has same structure as that of condition (see above)

## LFP-LFP Sync

This folder contains the mat file and saved figures for the condition-wise LFP-LFP sync spectrogram averaged across session averages

The mat file is named **Avg_LFP_LFP_sync.mat** and contains the following variables:
* sessions_avg

### sessions_avg

A (1xntargetpairs) matlab struct the condition-wise LFP power spectrogram averaged across multiple session averages

Fields:

* targets: the target areas between which LFP-LFP sync is computed
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * hs_tuned_sync: nSt x nHS struct (nSt = number of state onsets analysed, nHS = number of hand space conditions) containing LFP-LFP sync spectrogram average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsessions: number of sessions being averages
        * nsites: total number of sites in the sessions being analysed
        * hs_label: cell containing hand-space label
        * state: integer ID of the given state
        * state_name: a string indicating name of the state being analysed
        * ppc: struct containing the average LFP-LFP ppc spectrogram for given condition, time period around given state, and given hand-space label. This has the following fields:
            * ppcspctrm: (nsessionsxnfreqxnumtoi) array with mean ppc spectrogram (nfreqxnumtoi) for each of the session being analysed
            * time: (1xnumtoi) center of time bins
            * freq: (1xnfreq) center of frequency bins
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition
* difference: (1xnDiffConditions) struct containing the ppc spectrogram average difference between specified conditions lfp_tfa_cfg.diff_condition. This struct has same structure as that of condition (see above)

## LFP-LFP Syncspectrum

This folder contains the mat file and saved figures for the condition-wise LFP-LFP sync spectrogram averaged across session averages

The mat file is named **Avg_LFP_LFP_syncspctrm.mat** and contains the following variables:
* sessions_avg

### sessions_avg

A (1xntargetpairs) matlab struct the condition-wise LFP power spectrogram averaged across multiple session averages

Fields:

* targets: the target areas between which LFP-LFP sync is computed
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * hs_tuned_syncsp: nEp x nHS struct (nEp = number of epochs analysed, nHS = number of hand space conditions) containing LFP-LFP sync spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsessions: number of sessions being averages
        * nsites: total number of sites in the sessions being analysed
        * hs_label: cell containing hand-space label
        * epoch_name: a string indicating name of the epoch being analysed
        * ppc: struct containing the average LFP-LFP ppc spectrogram for given condition, time period around given state, and given hand-space label. This has the following fields:
            * ppcspctrm: (nsessionsxnfreq) array with mean ppc spectra (1xnfreq) for each of the session being analysed
            * freq: (1xnfreq) center of frequency bins
            * mean: (1xnfreq) average ppc spectra across sessions
            * error: (1xnfreq) ppc spectra error across sessions
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition

# Avg_across_sites

This folder contains the following sub-folders:

* LFP_Evoked - folder containing the condition-wise evoked LFP averaged across sites
* LFP_Power - folder containing the condition-wise LFP power spectra averaged across sites
* LFP_TFR - folder containing the condition-wise LFP power spectrograms averaged across sites
* LFP-LFP Sync - folder containing the condition-wise LFP-LFP phase sync spectrograms averaged across sites
* LFP-LFP Syncspectrum - folder containing the condition-wise LFP-LFP phase sync spectra averaged across sites

## LFP_Evoked

This folder contains the mat file and saved figures for the condition-wise evoked LFP averaged across sites

The mat file is named **LFP_Evoked_sites_average.mat** and contains the following variables:
* sites_avg

### sites_avg

A (1xntargets) matlab struct the condition-wise LFP power spectra averaged across multiple sites

Fields:

* target: the target area of which LFP recordings are analysed (eg: 'MIP_R', 'MIP_L', etc)
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * hs_tuned_evoked: nSt x nHS struct (nSt = number of state onsets analysed, nHS = number of hand space conditions) containing LFP spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsites: number of sites in the sessions being averaged
        * lfp: (nsites x numtoi) matrix containing evoked LFP average values for each site of given target area for the given time period around state onset
        * time: (1xnumtoi) vector containing time period of interest around a state onset
        * hs_label: cell containing hand-space label
        * state: integer ID of the given state
        * state_name: a string indicating name of the state being analysed
        * dimord: order of dimensions for field 'lfp'
        * mean: (1xnumtoi) vector containing evoked LFP values averaged across sites
        * error: (1xnumtoi) vector containing evoked LFP error across sites
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition

## LFP_Power 

This folder contains the mat file and saved figures for the condition-wise LFP power spectra averaged across sites

The mat file is named **LFP_Power_sites_avg.mat** and contains the following variables:
* sites_avg

### sites_avg

A (1xntargets) matlab struct the condition-wise LFP power spectra averaged across multiple sites

Fields:

* target: the target area of which LFP recordings are used (eg: 'MIP_R', 'MIP_L', etc)
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * hs_tuned_power: nE x nHS struct (nE = number of epochs analysed, nHS = number of hand space conditions) containing LFP spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsites: number of sites in the sessions being averaged
        * psd: (nsites x nfreq) matrix containing mean power spectra values for each site and each frequency of interest
        * freq: (1xnfreq) vector containing frequencies of interest
        * hs_label: cell containing hand-space label
        * dimord: order of dimensions for psd
        * mean: (1xnfreq) vector containing power spectra values averaged across sites
        * error: (1xnfreq) vector containing power spectra error across sites

## LFP_TFR

This folder contains the mat file and saved figures for the condition-wise LFP power spectrogram averaged across sites

The mat file is named **LFP_TFR_sites_avg.mat** and contains the following variables:
* sites_avg

### sites_avg

A (1xntargets) matlab struct the condition-wise LFP power spectrogram averaged across multiple sites of each target area

Fields:

* target: the target area of which LFP recordings are used (eg: 'MIP_R', 'MIP_L', etc)
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * hs_tuned_tfs: nSt x nHS struct (nSt = number of state onsets analysed, nHS = number of hand space conditions) containing LFP spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsites: number of sites being averaged
        * hs_label: cell containing hand-space label
        * state: integer ID of the given state
        * state_name: a string indicating name of the state being analysed
        * freq: struct containing the average LFP spectrogram for given condition, time period around given state, and given hand-space label. This has the following fields:
            * powspctrm: (nsitesxnfreqxnumtoi) array with mean power spectrogram (nfreqxnumtoi) for each of the site being analysed
            * time: (1xnumtoi) center of time bins
            * freq: (1xnfreq) center of frequency bins
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition
* difference: (1xnDiffConditions) struct containing the power spectrogram difference between specified conditions in lfp_tfa_cfg.diff_condition averaged across sites. This struct has same structure as that of 'condition' (see above)

## LFP-LFP Synch

This folder contains the mat file and saved figures for the condition-wise LFP-LFP sync spectrogram averaged across session averages

The mat file is named **Avg_LFP_LFP_sync.mat** and contains the following variables:
* sitepairs_avg

### sitepairs_avg

A (1xntargetpairs) matlab struct the condition-wise LFP ppc spectrogram averaged across multiple sitepairs

Fields:

* targets: the target areas between which LFP-LFP sync is computed
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * hs_tuned_sync: nSt x nHS struct (nSt = number of state onsets analysed, nHS = number of hand space conditions) containing LFP-LFP sync spectrogram average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsites: total number of sites in the sessions being analysed
        * hs_label: cell containing hand-space label
        * state: integer ID of the given state
        * state_name: a string indicating name of the state being analysed
        * ppc: struct containing the average LFP-LFP ppc spectrogram for given condition, time period around given state, and given hand-space label. This has the following fields:
            * ppcspctrm: (nsitesxnfreqxnumtoi) array with mean ppc spectrogram (nfreqxnumtoi) for each of the site being analysed
            * time: (1xnumtoi) center of time bins
            * freq: (1xnfreq) center of frequency bins
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition
* difference: (1xnDiffConditions) struct containing the ppc spectrogram difference between specified conditions lfp_tfa_cfg.diff_condition averaged across sitepairs. This struct has same structure as that of 'condition' (see above)

## LFP-LFP Syncspectrum

This folder contains the mat file and saved figures for the condition-wise LFP-LFP sync spectrogram averaged across session averages

The mat file is named **Avg_LFP_LFP_syncspctrm.mat** and contains the following variables:
* sitepairs_avg

### sitepairs_avg

A (1xntargetpairs) matlab struct the condition-wise LFP power spectrogram averaged across multiple sitepairs

Fields:

* targets: the target areas between which LFP-LFP sync is computed
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * hs_tuned_syncsp: nEp x nHS struct (nEp = number of epochs analysed, nHS = number of hand space conditions) containing LFP-LFP sync spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * nsites: total number of sites in the sessions being analysed
        * hs_label: cell containing hand-space label
        * epoch_name: a string indicating name of the epoch being analysed
        * ppc: struct containing the average LFP-LFP ppc spectrogram for given condition, time period around given state, and given hand-space label. This has the following fields:
            * ppcspctrm: (nsessionsxnfreq) array with mean ppc spectra (1xnfreq) for each of the session being analysed
            * freq: (1xnfreq) center of frequency bins
            * mean: (1xnfreq) average ppc spectra across sessions
            * error: (1xnfreq) ppc spectra error across sessions
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition

# LFP Analysis

This folder contains the single site and single session averages arranged into one sub-folder for each session. (A single session average is the average across sites recorded in a single session). The sub-folder for each session has an identical structure and contains the following folders: 

* Condition_based_Evoked_LFP: folder containing condition-wise evoked LFP average across trials for a single site and across sites of a single session. 
* Condition_based_LFP_Power: folder containing condition-wise LFP spectral power average across trials for a single site and across sites of a single session.
* Condition_based_TFS: folder containing condition-wise LFP power spectrogram average across trials for a single site and across sites of a single session.
* Condition_based_Sync: folder containing condition-wise LFP-LFP sync (ppc) spectrogram average across trials for a single sitepair and across sitepairs of a single session.
* Condition_based_Syncspectrum: folder containing condition-wise LFP-LFP sync (ppc) spectra average across trials for a single sitepair and across sitepairs of a single session.

## Condition_based_Evoked_LFP

This folder contains a mat file containing the evoked LFP results for a session, the figures representing the evoked LFP averaged across sites for given session, and a sub-folder 'sites' containing site-wise averages

The mat file is called LFP_evoked_<session name>.mat and contains a variable 'session_evoked'. 

### session_evoked

This is a matlab struct containing the following fields: 

* session: string indicating the name of session being analysed
* sites: (1xnsites) struct containing site-wise evoked LFP averages. Each element of 'sites' contains the following fields:
    * site_ID: string containing a unique ID for the site 
    * session: name of session 
    * target: target area for this site
    * use_for_avg: flag indicating whether to use this site while averaging across sites. A site is not used for averaging if for all the conditions, there does not exist a certain minimum number of non-noisy trials. 
    * condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
        * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
        * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition
        * hs_tuned_evoked: nSt x nHS struct (nSt = number of state onsets analysed, nHS = number of hand space conditions) containing LFP spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
            * lfp: (ntrials x numtoi) matrix containing evoked LFP average values for each trial of given site for the given time period around state onset
            * time: (1xnumtoi) vector containing time period of interest around a state onset
            * hs_label: cell containing hand-space label
            * state: integer ID of the given state
            * state_name: a string indicating name of the state being analysed
            * dimord: order of dimensions for field 'lfp'
            * mean: (1xnumtoi) vector containing evoked LFP values averaged across trials
            * error: (1xnumtoi) vector containing evoked LFP error across trials
            * trials: indices of trials considered for averaging
        * ntrials: number of completed trials for each hand-space condition
        * noisytrials: number of noisy trials for each hand-space condition

* session_avg: (1xntargets) matlab struct the condition-wise LFP evoked averaged across multiple sites of the given session. This struct has identical fields as that of the variable 'sites_avg' inside the LFP_Evoked_sites_average.mat file (see above)

## Condition_based_LFP_Power

This folder contains a mat file containing the LFP power spectra results for a session, the figures representing the LFP spectra averaged across sites for given session, and a sub-folder 'sites' containing site-wise averages

The mat file is called LFP_Power_<session name>.mat and contains a variable 'session_evoked'. 

### session_evoked

This is a matlab struct containing the following fields: 

* session: string indicating the name of session being analysed
* sites: (1xnsites) struct containing site-wise LFP spectra averages. Each element of 'sites' contains the following fields:
    * site_ID: string containing a unique ID for the site 
    * session: name of session 
    * target: target area for this site
    * use_for_avg: flag indicating whether to use this site while averaging across sites. A site is not used for averaging if for all the conditions, there does not exist a certain minimum number of non-noisy trials. 
    * condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
        * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
        * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition
        * hs_tuned_power: nE x nHS struct (nE = number of epochs analysed, nHS = number of hand space conditions) containing LFP spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
            * psd: (nsessions x nfreq) matrix containing mean power spectra values for each session and each frequency of interest
            * freq: (1xnfreq) vector containing frequencies of interest
            * hs_label: cell containing hand-space label
            * epoch_name: name of the epoch
            * dimord: order of dimensions for psd
            * mean: (1xnfreq) vector containing power spectra values averaged across sessions
            * error: (1xnfreq) vector containing power spectra error across sessions
            * trials: indices of trials considered for averaging
        * ntrials: number of completed trials for each hand-space condition
        * noisytrials: number of noisy trials for each hand-space condition

* session_avg: (1xntargets) matlab struct the condition-wise LFP spectra averaged across multiple sites of the given session. This struct has identical fields as that of the variable 'sites_avg' inside the LFP_Power_sites_avg.mat file (see above)

## Condition_based_TFS

This folder contains a mat file containing the LFP power spectrogram results for a session, the figures representing the LFP spectra averaged across sites for given session, and a sub-folder 'sites' containing site-wise averages

The mat file is called LFP_TFR_<session name>.mat and contains a variable 'session_tfs'. 

### session_tfs

* session: string indicating the name of session being analysed
* sites: (1xnsites) struct containing site-wise LFP spectra averages. Each element of 'sites' contains the following fields:
    * site_ID: string containing a unique ID for the site 
    * session: name of session 
    * target: target area for this site
    * use_for_avg: flag indicating whether to use this site while averaging across sites. A site is not used for averaging if for all the conditions, there does not exist a certain minimum number of non-noisy trials. 
    * condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
        * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
        * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition
        * hs_tuned_tfs: nSt x nHS struct (nSt = number of state onsets analysed, nHS = number of hand space conditions) containing LFP spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
            * hs_label: cell containing hand-space label
            * state: integer ID of the given state
            * state_name: a string indicating name of the state being analysed
            * freq: struct containing the average LFP spectrogram for given condition, time period around given state, and given hand-space label. This has the following fields:
                * powspctrm: (ntrialsxnfreqxnumtoi) array with power spectrogram (nfreqxnumtoi) for each trial
                * time: (1xnumtoi) center of time bins
                * freq: (1xnfreq) center of frequency bins
            * trials: indices of trials for the given condition
        * ntrials: number of completed trials for each hand-space condition
        * noisytrials: number of noisy trials for each hand-space condition
    * difference: (1xnDiffConditions) struct containing difference between the average power spectrograms for specified conditions in lfp_tfa_cfg.diff_condition. This struct has same structure as that of condition (see above)
* session_avg: (1xntargets) matlab struct the condition-wise LFP spectra averaged across multiple sites of the given session. This struct has identical fields as that of the variable 'sites_avg' inside the LFP_TFR_sites_avg.mat file (see above)

## Condition_based_Sync

This folder contains the results of LFP-LFP phase synchronization averaged across multiple trials for single sitepair and averaged across multiple sitepairs of a single session. This folder contains one sub-folder for each of the sitepair analysed. All these sub-folders are identical and contain resulting figures of averaging across multiple trials from a sitepair and also a mat file storing the corresponding results. The mat file is called 'sitepair_sync_<site1-site2>.mat' and contains a variable 'sitepair_sync'. 

### sitepair_sync

This variable is a struct containing the following fields:

* sites: 1x2 cell array containing the IDs of the sites in the sitepair
* session: name of session in which the data were recorded
* targets: the target areas for the sites in the given sitepair
* use_for_avg: flag indicating whether to use this sitepair while averaging across sitepairs. A sitepair is not used for averaging if for all the conditions, there does not exist a certain minimum number of non-noisy trials for both sites. 
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition
    * hs_tuned_sync: nSt x nHS struct (nSt = number of state onsets analysed, nHS = number of hand space conditions) containing LFP ppc spectrogram average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * hs_label: cell containing hand-space label
        * state: integer ID of the given state
        * state_name: a string indicating name of the state being analysed
        * ppc: struct containing the average LFP spectrogram for given condition, time period around given state, and given hand-space label. This has the following fields:
            * ppcspctrm: (ntrialsxnfreqxnumtoi) array with ppc spectrogram (nfreqxnumtoi) for each trial
            * time: (1xnumtoi) center of time bins
            * freq: (1xnfreq) center of frequency bins
            * dimord: order of dimension of ppcspctrm
        * trials: indices of trials for the given condition
    * ntrials: number of completed trials for each hand-space condition
    * noisytrials: number of noisy trials for each hand-space condition
* difference: (1xnDiffConditions) struct containing the average spectrogram difference between the specified conditions in lfp_tfa_cfg.diff_condition. This struct has same structure as that of condition (see above)

## Condition_based_Syncspectrum

This folder contains the results of LFP-LFP phase synchronization averaged across multiple trials for single sitepair and averaged across multiple sitepairs of a single session. This folder contains one sub-folder for each of the sitepair analysed. All these sub-folders are identical and contain resulting figures of averaging across multiple trials from a sitepair and also a mat file storing the corresponding results. The mat file is called 'LFP-LFP_syncspctrm_<site1-site2>.mat' and contains a variable 'sitepair_syncspctrm'. 

### sitepair_syncspctrm

This variable is a struct containing the following fields:

* sites: 1x2 cell array containing the IDs of the sites in the sitepair
* session: name of session in which the data were recorded
* targets: the target areas for the sites in the given sitepair
* use_for_avg: flag indicating whether to use this sitepair while averaging across sitepairs. A sitepair is not used for averaging if for all the conditions, there does not exist a certain minimum number of non-noisy trials for both sites. 
* condition: 1xnC struct (nC = number of conditions analysed, a condition being a combination of type-effector, choice, and perturbation) containing following fields: 
    * label: a string label indicating the condition being analysed (a condition being a combination of type-effector, choice, and perturbation)
    * cfg_condition: struct which stores the type, effector, choice and perturbation values for the given condition
    * hs_tuned_syncsp: nEp x nHS struct (nEp = number of epochs analysed, nHS = number of hand space conditions) containing LFP-LFP sync spectra average for a given condition for each epoch and hand-space condition. Each element of this struct is a 1x1 struct which contains the following fields:
        * hs_label: cell containing hand-space label
        * epoch_name: a string indicating name of the epoch being analysed
        * ppc: struct containing the average LFP-LFP ppc spectrogram for given condition, time period around given state, and given hand-space label. This has the following fields:
            * ppcspctrm: (ntrialsxnfreq) array with mean ppc spectra (1xnfreq) for each of the trial being analysed
            * freq: (1xnfreq) center of frequency bins
            * mean: (1xnfreq) average ppc spectra across trials
            * error: (1xnfreq) ppc spectra error across trials
        * trials: indices of trials for the given condition
    * ntrials: number of completed trials for each hand-space condition
    * noisytrials: number of noisy trials for each hand-space condition

# Processed LFP

This folder contains the LFP raw data, power spectrograms and trials info arranged trial-wise for each site as well as the cross power spectrograms for each sitepair arranged trial-wise (cross power spectrograms are available only when LFP-LFP sync is being computed. i.e., lfp_tfa_cfg.analyses contains either 'sync' or 'syncspctrm'). This folder contains sub-folders, one for each session which contains the data for all the sites recorded within that session. Each of these subfolder are identical and contain one mat file for each site, named as 'site_lfp_pow_<site_ID>.mat'. This mat file consists of a variable named 'site_lfp' which has the following fields: 

* session: name of session
* site_ID: unique Id for the site
* target: the target area for this site
* recorded_hemisphere: the hemisphere being recorded by this site
* ref_hemisphere: reference hemisphere for ipsi- and contra- labeling
* xpos: electrode x position
* ypos: electrode y position
* zpos: electrode depth
* ntrials: total number of trials
* noisytrials: number of trials detected as noisy
* trials: (1xntrials) struct containing the trial-wise conditions, raw LFP data, and LFP power spectrograms. 
    * type: integer representing trial type
    * effector: integer representing trial effector
    * run: integer representing #run
    * block: integer representing #block
    * choice: whether trial is choice or instructed
    * lfp_data: (1xnsamples) vector containing raw LFP data
    * time: (1xnsamples) LFP timestamps
    * fsample: sampling freq (Hz)
    * tsample: sampling time (s)
    * reach_hand: hand used for reaching target
    * reach_space: space on which target appeared
    * hndspc_lbl: hand space label
    * perturbation: integer representing control/inactivation
    * noisy: whether trial is noisy or not
    * states: (1xnSt) struct (nSt = number of states) with info about the state onsets
        * id: ID of the state
        * onset_t: state onset time
        * onset_s: state onset sample
    * trial_period: start and end timestamp of the trial
    * tfs: struct containing LFP power spectrogram for the trial
        * label: same as site_ID
        * freq: (1xnfreq) center of freq bins
        * time: (1xnumtoi) center of time bins
        * powspctrm: (1xnfreqxnumtoi) LFP power spctrogram for one trial

Sometimes a sub-folder called 'crossspectrum', which contains mat files for each sitepair, named as sites_crosspow_<site1-site2>.mat. This mat file contains a variable named sitepair_crosspow which has the following fields: 

* session: name of session
* sites: site IDs of pair of sites
* targets: target areas of site pair
* trials: (1xntrials) struct containing the trial-wise conditions, raw LFP data, and LFP-LFP cross spectrograms. Instead of the field 'tfs' in site_lfp, it has a field 'csd'. All other fields are same. 
    * csd: cross power spectrogram between sitepair
        * label: site IDs of pair of sites
        * freq: (1xnfreq) center of freq bins
        * time: (1xnumtoi) center of time bins
        * powspctrm: (2xnfreqxnumtoi) LFP power spctrogram for both sites for one trial
        * crsspctrm: (1xnfreqxnumtoi) LFP cross spctrogram between sites for one trial        
    



