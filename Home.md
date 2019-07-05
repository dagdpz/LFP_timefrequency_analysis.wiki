Welcome to the LFP_timefrequency_analysis wiki!

# LFP time frequency analysis

This document walks through the time frequency analysis pipeline for LFP. It focuses on the settings, process flow and organization of data structures

## Settings

This section explains the settings to be configured for running the LFP time frequency analysis. All settings which can be configured are saved inside a structure called `lfp_tfa_cfg` which is set by the function `lfp_tfa_define_settings`. The different fields of the structure are

1. `lfp_tfa_cfg.version` - a version to be defined for the analysis. This can be a user defined string to indicate the version of the analysis. The analysis results will be stored in different folders for different versions. Therefore, if same settings has to be applied for two analyses, a different value can be set as `lfp_tfa_cfg.version`
2. `lfp_tfa_cfg.info_filepath` - absolute path to the sorted neurons excel file, from which information about sessions and
 individual sites can be obtained (for future use)
3. `lfp_tfa_cfg.use_datasets` - dataset to be used for analysis, see entry **Set** in the sorted neurons excel file
 only those sessions belonging to **Set** = `lfp_tfa_cfg.use_datasets` will be used for analysis
4. `lfp_tfa_cfg.results_folder` - absolute path to the folder where the results of analysis should be stored. The results will be stored under a sub-sub folder below `lfp_tfa_cfg.results_folder`, which can be found as `lfp_tfa_cfg.results_folder`\[current date]\ver_'`lfp_tfa_cfg.version`'. For example, if 
`lfp_tfa_cfg.results_folder = 'Y:\Personal\Sarath\Results\LFP_TFA_Results';` and 
`lfp_tfa_cfg.version = 'Linus_inactivation'` and current date is 04-Jul-2019
then results will be stored under 'Y:\Personal\Sarath\Results\LFP_TFA_Results\04-Jul-2019\ver_Linus_inactivation'
5. `lfp_tfa_cfg.session_info` - info about sessions to be analysed
 should be a 1 x N struct, N = number of sessions to analyse
 Each struct element the struct should contain the following fields:
       Monkey:         name of monkey (string)
       Date:           recording date (string of format YYYYMMDD)
       Input_file:     Absolute path to the file containing LFP data for the session
       Preinj_blocks:  Blocks to be considered for pre-injection, typically 0
       Postinj_blocks: Blocks to be considered for post-injection, can be integer, array of integers, 'all' or 'allbutone' 
           'all' - all post-injection blocks will be combined
           'allbutfirst' - all blocks from the second post-injection block will be combined
           integer - only one block (whose block number is specified by the given integer) is considered for post- 
           injection
           integer array - all blocks from integer array are considered as post-injection
6. `lfp_tfa_cfg.analyses` - what kind of analyses should be performed on LFP data
This field should be a cell array of strings 
 Currently supported analyses are 'tfs', 'evoked', 'pow', and 'sync'
       'tfs'       - LFP time frequency spectrogram average for given conditions and time windows
       'evoked'    - LFP evoked response average for given conditions and time windows
       'pow'       - LFP power spectrum average for given conditions and epochs
       'sync'      - LFP-LFP phase synchronization measure for given conditions and
           time windows
7. `lfp_tfa_cfg.compare.targets` - targets to be included in the analysis
This field should be a cell array of strings which indicate the target names. The target names should be same as the target field in the LFP data structure. Those targets which are not in the analysed sessions will be ignored
 Example:
     `lfp_tfa_cfg.compare.targets = {'MIPa_R', 'MIPa_L', 'dPul_R', 'dPul_L'}; `
8. `lfp_tfa_cfg.compare.target_pairs` - target pairs to be included for LFP-LFP sychronization. 
This field is only required if `lfp_tfa_cfg.analyses` contains 'sync'. This field should be a 1xN cell array of 1x2 cell array of strings which indicate the target pairs between which the LFP-LFP phase synchronization should be calculated
Example:
    `lfp_tfa_cfg.compare.target_pairs = {{'MIP_R', 'MIP_R'}, {'MIP_R', 'MIP_L'}, {'MIP_L', 'MIP_L'}}; `
9. `lfp_tfa_cfg.ref_hemisphere` - reference hemisphere for hand-space labelling
This field can take values 'R' (for right hemisphere) or 'L' (for left hemisphere)
`lfp_tfa_cfg.ref_hemisphere` is used for labelling contra and ipsi hand and space
Set `lfp_tfa_cfg.ref_hemisphere` to lesioned hemishere for ipsi lesional and contra lesional labeling
Set `lfp_tfa_cfg.ref_hemisphere` to recorded hemishere for ipsi lateral and contra lateral labeling
10. `lfp_tfa_cfg.maxsites` - maximum no:of sites to analyse from each session
 If maxsites < total number of sites in a session, only maxsite number of sites will be analysed, Set to infinity to 
 analyse all sites
 Examples:
     * `lfp_tfa_cfg.maxsites = 2;` only first two sites will be analysed from  each session
     * `lfp_tfa_cfg.maxsites = inf;` all the sites will be analysed from each session
11. `lfp_tfa_cfg.compare.types` - trial types to be included in the analysis
 This field should be a vector of integers specifying the types to be analysed. 
 Entries should be same as one of the type specified in the 'type' field in the input LFP data
 Example: 
 * `lfp_tfa_cfg.compare.types = [4];` - only analyse trials with type = 4
 * `lfp_tfa_cfg.compare.types = [4, 2];` - analyse trials with type = 4 and type = 2 separately
 * `lfp_tfa_cfg.compare.types = nan;` - Ignore trial type (trials with any type value are combined)
12. `lfp_tfa_cfg.compare.effectors` - effectors to be included in the analysis
 This field should be a vector of integers specifying the effectors to be included in analysis. 
 Entries should be same as one of the type specified in the 'effector' field in the input LFP data
 Example: 
 * `lfp_tfa_cfg.compare.types = [4];` - analyse only trials with effector = 4
 * `lfp_tfa_cfg.compare.types = [4, 6];` - analyse trials with effector = 4 and effector = 6 separately
 * `lfp_tfa_cfg.compare.types = nan;` - Ignore effector (trials with any effector value are combined)
13. `lfp_tfa_cfg.compare.choice_trials` - which type of choice trials are to be included in the analysis
 Examples:
 * `lfp_tfa_cfg.compare.choice_trials = 0;`  analyse only instructed trials
 * `lfp_tfa_cfg.compare.choice_trials = 1;`  analyse only choice trials
 * `lfp_tfa_cfg.compare.choice_trials = [0, 1];` - analyse choice and instructed trials separately
 * `lfp_tfa_cfg.compare.choice_trials = nan;` - ignore choice (both choice and instructed trials are combined)
14. lfp_tfa_cfg.compare.reach_hands - reach hands to be included for analysis
 This field can contain only values 'R', 'L' or nan
 Examples: 
 * `lfp_tfa_cfg.compare.reach_hands = {'L'};` include only those trials in which reach hand is left
 * `lfp_tfa_cfg.compare.reach_hands = {'R'};` include only those trials in which reach hand is right
 * `lfp_tfa_cfg.compare.reach_hands = {'L', 'R'};` analyse the trials in which reach hand is left and right separately
 * `lfp_tfa_cfg.compare.reach_hands = nan;` ignore hand label (trial with any hand label is combined)
15. `lfp_tfa_cfg.compare.reach_spaces` - reach space to be included for analysis
 This field should be nan or a cell array that contain only values 'R', 'L'
 Examples:
 1. `lfp_tfa_cfg.compare.reach_hands = {'L'};` include only those trials in which reach hand is left
 2. `lfp_tfa_cfg.compare.reach_hands = {'R'};` include only those trials in which reach hand is right
 3. `lfp_tfa_cfg.compare.reach_hands = {'L', 'R'};` analyse the trials in which reach hand is left and right separately
 4. `lfp_tfa_cfg.compare.reach_hands = nan;` ignore hand label (trial with any hand label is combined)
16. `lfp_tfa_cfg.compare.exclude_handspace` - hand space combinations to be excluded from analysis
 This field should be a cell array with each element containing the hand and space label to be excluded
 If no hand-space conditions are to be excluded, leave empty
 Example:
 1. lfp_tfa_cfg.compare.exclude_handspace = {'LR', 'RL'}; exclude left hand right space and right hand left space trials
 2. lfp_tfa_cfg.compare.exclude_handspace = {'LL', 'RR'}; exclude left hand left space and right hand right space trials
 3. lfp_tfa_cfg.compare.exclude_handspace = {'RL', 'RR'}; exclude right hand left space and right hand right space trials
 4. lfp_tfa_cfg.compare.exclude_handspace = {}; no hand-space labels excluded from analysis
17. `lfp_tfa_cfg.compare.perturbations` - perturbations to be included in the analysis
 This field should be nan, 0, 1 or [0, 1]
 Examples:
 lfp_tfa_cfg.compare.perturbations = 0; analyse only pre-injection trials
 lfp_tfa_cfg.compare.perturbations = 1; analyse only post-injection trials
 lfp_tfa_cfg.compare.perturbations = [0, 1]; consider the pre-injection and post-injection trials separately
 lfp_tfa_cfg.compare.perturbations = nan; combine the trials with any perturbation value 
18. `lfp_tfa_cfg.diff_condition` - differences in conditions to be analysed for LFP time frequency spectrogram and LFP-LFP phase synchronization measures
 This field should be a cell array, with each entry being another cell array. Each entry should specify the condition to 
 be compared and the respective values. For example, `lfp_tfa_cfg.diff_condition(1) = {{'perturbation', {0, 1}}};` would 
 compare post- and pre-injection trials (make a plot of Post - Pre). Two comparisons can be nested. For example, 
 `lfp_tfa_cfg.diff_condition(2) = {{'perturbation', {0, 1}, 'choice', {0, 1}}};` computes the difference between post and 
 pre-injection trials among instructed trials and choice trials separately and then compute a difference between these. 
 i.e., Choice(Post - Pre) - Instructed(Post - Pre). Currently differences can be calculated between choices and 
 perturbations. 
19. `lfp_tfa_cfg.trialinfo.start_state` - ID of the reference state which indicates start of a trial
 Example:
 `lfp_tfa_cfg.trialinfo.start_state = lfp_tfa_states.FIX_ACQ;` reference for  trial start is the onset of fixation 
 acquisition
20. `lfp_tfa_cfg.trialinfo.ref_tstart` - offset to be considered from the onset of trial start reference state for 
 calculating the trial start time
 i.e., trial start time = onset of trial start state + start offset
 Examples: 
 1. `lfp_tfa_cfg.trialinfo.ref_tstart = -0.5;` trial start time = onset time of lfp_tfa_cfg.trialinfo.start_state - 0.5
 2. `lfp_tfa_cfg.trialinfo.ref_tstart = 0.5;` trial start time = onset time of lfp_tfa_cfg.trialinfo.start_state + 0.5
21. `lfp_tfa_cfg.trialinfo.end_state` - ID of the reference state which indicates start of a trial
 Example:
 lfp_tfa_cfg.trialinfo.end_state = lfp_tfa_states.TAR_HOL; reference state for trial start is the onset of target hold
22. `lfp_tfa_cfg.trialinfo.ref_tend` - offset to be considered from the onset of trial end reference state for calculating the trial end time
 i.e., trial end time = onset of trial end state + end offset
 Example:
 1. `lfp_tfa_cfg.trialinfo.ref_tend = 0.5;` trial start time = onset time of lfp_tfa_cfg.trialinfo.end_state + 0.5;
 2. `lfp_tfa_cfg.trialinfo.ref_tend = -0.5;` trial start time = onset time of lfp_tfa_cfg.trialinfo.end_state - 0.5

Following settings are used for `ft_freqanalysis `in FieldTrip toolbox, see [ft_freqanalysis](http://www.fieldtriptoolbox.org/reference/ft_freqanalysis/) for more details
23. `lfp_tfa_cfg.tfr.method` - method for calculating the LFP power spectra
This can be 'mtmconvol' or 'wavelet'. This field will be used as `cfg.method` for ft_freqanalysis
 Example:
 1. `lfp_tfa_cfg.tfr.method = 'wavelet';`  implements wavelet time frequency transformation (using Morlet wavelets) based 
 on multiplication in the frequency domain.
 2. `lfp_tfa_cfg.tfr.method = 'mtmconvol';` implements multitaper time-frequency transformation based on multiplication in 
 the frequency domain
24. `lfp_tfa_cfg.tfr.foi` - frequencies of interest (in Hz). This will be used as `cfg.foi` for `ft_freqanalysis`
 Example
 * lfp_tfa_cfg.tfr.foi = logspace(log10(2), log10(120), 60); 60 log-spaced frequencies from 2Hz to 120 Hz
 * lfp_tfa_cfg.tfr.foi = 2:2:100; Frequencies from 2HZ to 100Hz in a step of 2Hz
25. `lfp_tfa_cfg.tfr.timestep` - number of lfp samples to step for the sliding time window. This field will be used to define the `cfg.toi` for `ft_freqanalysis`
Example:
 * `lfp_tfa_cfg.tfr.timestep  = 25;`  the sliding time window steps by an amount equal to 25 lfp samples. 

26. `lfp_tfa_cfg.tfr.width` - width of the wavelets in number of cycles (For method = 'wavelet', Ignored for other methods)

Making the value smaller will increase the temporal resolution at the expense of frequency resolution and vice versa. Wavelet duration = width / F / pi (F = frequency), i.e., wavelet duration decreases with frequency
For example, if width = 6, and considered frequency F = 30 Hz, wavelet duration = 6/30/pi = 0.0637 s
Example usage: 
 * `lfp_tfa_cfg.tfr.width = 6;` wavelet of width 6 cycles 

27. `lfp_tfa_cfg.tfr.taper` - taper (single or multiple) to be used (To be used only when `lfp_tfa_cfg.tfr.method = 'mtmconvol';`, leave empty for others) This field will be used as `cfg.taper` when `cfg.method = 'mtmconvol` for `ft_freqanalysis`

Taper can be 'dpss', 'hanning' or many others
 * 'hanning' - conventional single taper
 * 'dpss' - multiple tapers based on discrete prolate spheroidal sequences (DPSS), also known as the Slepian sequence

28. `lfp_tfa_cfg.tfr.tapsmofrq` - the width of frequency smoothing in Hz (= fw). Note that 4 Hz smoothing means plus-minus 4 Hz, i.e. a 8 Hz smoothing box. This field should be a vector of size 1 x numfoi (Used only when `lfp_tfa_cfg.tfr.method = 'mtmconvol';`, Leave empty for lfp_tfa_cfg.tfr.method= 'wavelet')
 Example usage: 
 * `lfp_tfa_cfg.tfr.tapsmofrq  = 0.4 *cfg.foi;` the smoothing will increase with frequency.

29. `lfp_tfa_cfg.tfr.t_ftimwin` - length of the sliding time-window in seconds (= tw). Should be vector of length 1 x numfoi. Following relation must hold: 

K = 2twfw-1, where K is required to be larger than 0,  K is the number of tapers applied

Example usage:
 * `lfp_tfa_cfg.tfr.t_ftimwin  = 5./cfg.foi;`  5 cycles per window window length decreases with frequency

30. `lfp_tfa_cfg.sync.measure` - measure of LFP-LFP phase synchronization. Can be only 'ppc' currently. `lfp_tfa_cfg.sync.measure = 'ppc';` calculates pairwise phase consistency. This entry will be used as `cfg.method` for performing `ft_connectivityanalysis`. 

Following settings are used by the function which detects the noisy LFP trials

31. `lfp_tfa_cfg.noise.detect` - whether or not to apply noise rejection. Set to zero to accept all trials. Set to 1 to run the noise trial detection methods. 

32. `lfp_tfa_cfg.noise.methods` - methods to be used for noisy trial detection (for future use). Can be 'amp', 'std', 'diff', 'pow'

 * 'amp' - Noise detection based on LFP raw amplitude thresholding
 * 'std' - Noise detection based on LFP trial standard deviation thresholding
 * 'diff' - Noise detection based on LFP differential amplitude thresholding
 * 'pow' - Noise detection based on LFP spectral power thresholding

### Noise detection based on LFP raw amplitude thresholding
A trial is rejected if N consecutive LFP sample amplitudes are beyond a specified threshold. Threshold is defined by the mean and standard deviation of LFP amplitude across a whole session as T_amp = mean(LFP) + K.std(LFP)
### Noise detection based on LFP trial standard deviation thresholding
A trial is rejected if the LFP amplitude standard deviation for that trial is greater than or equal to K times the LFP standard deviation for the whole session. 
### Noise detection based on LFP differential amplitude thresholding
A trial is rejected if N consecutive samples of LFP differential amplitude are beyond a specified threshold. Threshold is defined by the mean and standard deviation of LFP differential amplitude across a whole session as T_diff = mean(diff_LFP) + K.std(diff_LFP)
### Noise detection based on LFP spectral power thresholding
A trial is rejected if in the LFP time frequency spectrogram,  at least half of the frequency bins have spectral power greater than a threshold for any time bin of that trial. The threshold is defined by the mean and standard deviation of LFP spctral power across different frequency bins for the whole session. i.e., T_pow(f) = mean(LFP_pow(f)) + K.std(LFP_pow(f))

33. `lfp_tfa_cfg.noise.amp_thr` - number of standard deviations from LFP amplitude mean to be considered for LFP amplitude thresholding

34. `lfp_tfa_cfg.noise.amp_N` - number of consecutive LFP amplitude samples beyond threshold to be considered for marking  a noisy trial

35. `lfp_tfa_cfg.noise.std_thr` - number of standard deviations of a trial LFP w.r.t LFP std of all trials to consider a trial to be noisy

36. `lfp_tfa_cfg.noise.diff_thr` - number of standard deviations from LFP differential amplitude mean to be considered for LFP differential amplitude thresholding

37. `lfp_tfa_cfg.noise.diff_N` - number of consecutive LFP differential amplitude samples beyond threshold to be considered for marking  a noisy trial

38. `lfp_tfa_cfg.noise.pow_thr` - number of standard deviations from mean LFP spectral power to be considered for LFP spectral power thresholding

39. `lfp_tfa_cfg.noise.plottrials` - whether to plot single trial LFP amplitude, differential amplitude and time frequency spectrogram. Set to 0 for not plotting the single trials and 1 otherwise (consumes a lot of time if single trials are plotted). 

Following settings are used for baseline power calculation and power normalization

40. `lfp_tfa_cfg.baseline_ref_state` - ID of the reference state around which baseline should be considered, see  `lfp_tfa_global_define_states`
Examples
 * `lfp_tfa_cfg.baseline_ref_state = lfp_tfa_states.CUE_ON;` considers cue onset as the reference state for baseline 
 period
 * `lfp_tfa_cfg.baseline_ref_state = ''; ` consider the whole trial period for baseline

41. `lfp_tfa_cfg.baseline_ref_period` - time period of interest relative to onset of baseline_ref_state for baseline power calculation. If lfp_tfa_cfg.baseline_ref_state = '', lfp_tfa_cfg.baseline_ref_period is set to 'trial' indicating that the complete trial period will be used for baseline power calculation. Otherwise, the user needs to set a time period to be considered relative to onset of baseline_ref_state 

Example usage:
 * `lfp_tfa_cfg.baseline_ref_period = [-0.5 -0.1];` considers the time period -0.5 s to -0.1 s from the onset of 
 baseline_ref_state (i.e., if lfp_tfa_cfg.baseline_ref_state = lfp_tfa_states.CUE_ON, time period from -0.5 s to -0.1s 
 from the cue onset is considered as baseline period)

42. `lfp_tfa_cfg.baseline_perturbation` - which perturbation blocks to be considered for baseline power calculation
If only pre-injection or only post-injection block are analysed, baseline power is calculated from the analysed perturbation block. If both pre- and post-injection blocks are analysed, the perturbation block(s) to be used for baseline power calculation should be set in this field. 

Example usage:
 * lfp_tfa_cfg.baseline_perturbation = 0; only perturbation block 0 (pre-injection) is used for baseline power calculation
 * lfp_tfa_cfg.baseline_perturbation = [0, 2]; combines perturbation blocks 0 (pre-injection) and 2 (post-injection), but 
   is not recommended since it does not help in comparing the pre- and post-injection effects
 * lfp_tfa_cfg.baseline_perturbation = [2, 3]; combines perturbation blocks 2 and 3 (post-injection)

43. `lfp_tfa_cfg.baseline_use_choice_trial` - whether to consider choice (1) or instructed trials (0) in baseline power  calculation. If only instructed or only choice trials are analysed, the analysed choice will be used for baseline power. If both instructed and choice trials are analysed, which choice(s) of trials to be used for baseline power should be specified in this field. 

Example usage: 
 * `lfp_tfa_cfg.baseline_use_choice_trial = 0;` consider only instructed trials
 * `lfp_tfa_cfg.baseline_use_choice_trial = 1;` consider only choice trials
 * `lfp_tfa_cfg.baseline_use_choice_trial = [0, 1];` consider both instructed and choice trials

44. `lfp_tfa_cfg.analyse_states` - define the time windows arounds the state onsets to analyse for LFP time frequency spectrograms, evoked LFP response and LFP-LFP phase synchronization

This field must be a Nx4 cell array, N = number of windows to analyse. Each row corresponds to one state and contain following elements
 * ID of state around whose onset the window is referenced, see lfp_tfa_global_states, Example:  lfp_tfa_states.CUE_ON
 * Name of the reference state (window) - string (used for labeling purposes in plots) eg: 'Cue'
 * Start time offset - offset in seconds from reference state onset for the start of time window. i.e., start time = 
 Reference state onset time + Start time offset
 * End time offset - offset in seconds from ref. state onset for end of time window. i.e., end time = Ref. state onset 
 time + end time offset

Example usage: 
* `lfp_tfa_cfg.analyse_states = {lfp_tfa_states.CUE_ON,    'Cue',      -0.5,   0.9;...`
                             `lfp_tfa_states.REA_INI,    'Reach',    -0.3,   0.5};`

45. `lfp_tfa_cfg.analyse_epochs` - define the epochs to analyse for LFP power spectrum. Must be a Nx4 cell array, N = number of epochs to analyse

Each row corresponds to one epoch and contain following elements: 
 * Identifier of state whose onset to which the epoch is referred, see `lfp_tfa_global_states`, Example:  `lfp_tfa_states.CUE_ON`
 * Name of the epoch - string (used for labeling purposes in plots) eg: 'FHol'
 * Start time offset - offset in seconds from reference state onset for the epoch start. i.e., Epoch start time = 
   Reference state onset time + Start time offset
 * End time offset - offset in seconds from ref. state onset for epoch end
% Epoch end time = Ref. state onset time + end time offset

Example usage: 
 * `lfp_tfa_cfg.analyse_epochs = {lfp_tfa_states.CUE_ON,     'FHol',    -0.3 ,    0  ;...
                                  lfp_tfa_states.CUE_ON,     'Cue' ,    0.05 ,    0.2 ; ...
                                  lfp_tfa_states.DEL_PER,    'EDel',    0.3 ,     0.6 ; ...
                                  lfp_tfa_states.TAR_ACQ,    'Del',     -0.3 ,    0  ; ...
                                  lfp_tfa_states.REA_INI,    'PreR',    -0.3 ,    -0.05 ; ...
                                  lfp_tfa_states.REA_END,    'PeriR',   -0.2 ,    0.2 ; ...
                                  lfp_tfa_states.SUCCESS,    'THol',    -0.3 ,    0    };`

2. `data_folder` - folder which contains the LFP data (in the format same as Lukas' pipeline, eg: sites_Linus_20160722.mat)
3. `trialinfo.start_state` - ID of the state which marks the beginning of a trial period
4. `trialinfo.end_state` - ID of the state which marks the end of a trial period
5. `lesional_hemisphere` - Hemisphere inactivated or to be inactivated (R/L)
6. `tfr.method` - method to be used for calculating the spectra using FieldTrip's `ft_freqanalysis` ('mtmfft'/'mtmconvol'/'wavelet'). See also [http://www.fieldtriptoolbox.org/reference/ft_freqanalysis/](http://www.fieldtriptoolbox.org/reference/ft_freqanalysis/)
7. `tfr.width` - number of cycles of the wavelet
8. 

## Process flow

### Main file: lfp_tfa_mainscript.m 

Read, process and analyse LFP data for one session using time frequency spectrograms for specified conditions and 4 hand-space tunings. 

1. User selects the folder with LFP data (.mat file with processed LFP from Lukas' pipeline, example: Y:\Projects\PPC_pulv_eye_hand\ephys\MIP_dPul_inj_working_post_sfn\sites_Linus_20170622.mat)
2. Folder to save the results is created in the same folder as the data file
3. Function call (lfp_tfa_define_states) to get information about states as a structure (all_states)
4. Indicate the number of sites (maxsites). Set to inf to analyse all sites of a session. 
5. Read processed LFP 
  * Function call (lfp_tfa_read_LFP) to read the processed LFP from the data folder and calculate trial-wise time frequency spectrograms. 
6. Reject noisy LFP trials
  * Configure noise rejection settings - cfg_noise
  * Function call (lfp_tfa_reject_noisy_trials) to mark noisy LFP trails for all analysed sites in a session
7. Compute LFP baseline power for each site
  * Configure baseline calculation settings - cfg_tfs
  * Function call (lfp_tfa_compute_baseline) to compute mean and standard deviation of LFP spectral power during baseline period for each site
8. Plot average time frequency response and evoked LFP response for different conditions for eacj site and average across sites. 
  * Configure plot settings - cfg_condition, cfg_baseline, analyse_states
  * Function call (lfp_tfa_compute_plot_tfr) to compute the average time frequency response and evoked LFP response for each site for given conditions and plot site average and average across sites

### lfp_tfa_define_states.m 

Function which prepares a structure containing configuration for analysis of states 

**`all_states = lfp_tfa_define_states(results_fldr)`**

Inputs:
  * results_fldr: folder to save the resulting structure

Outputs:
  * all_states: structure containing states configuration

### lfp_tfa_read_LFP.m

Function to read the processed LFP from the data folder and calculate trial-wise time frequency spectrograms using cycle-based wavelet approach.

**`states_lfp = lfp_tfa_create_ft_datatype( session_filename, all_states, maxsites, root_results_fldr )`**

Inputs: 
  * session_filename: path to folder containing LFP data (from step1)
  * all_states: info about states (from step 3)
  * maxsites: maximum no:of sites to be analysed from the session (maxsites, step 4)
  * root_results_fldr : folder to save results (from step 2)

Outputs: 
  * states_lfp: struct of size (1, nsites) containing relevant LFP data from successful trials. For information about the fields, see 

### lfp_tfa_reject_noisy_trials.m

Function to mark noisy LFP trails for all analysed sites in a session

[states_lfp, noisy_trials] = lfp_tfa_reject_noisy_trials(states_lfp, lfp_tfa_cfg.noise);

Inputs: 
  * states_lfp: structure of size (1, nsites) containing LFP data and time frequency histograms of successful trials. 
  * lfp_tfa_cfg.noise: structure containing configurations for noise detection criteria

Outputs:
  * states_lfp: same structure as input, but with an additional field 'noisy' under field 'trials' which indicates if the trial is noisy (1) or not noisy(0)

Four different noise rejection criteria are used: 

1. A trial is marked noisy if atleast lfp_tfa_cfg.noise.amp_N consecutive raw LFP samples are beyond a threshold. The threshold is calculated from the mean and standard deviation of raw LFP data across all trial periods for a site. 

Raw LFP threshold = mean +/- (lfp_tfa_cfg.noise.amp_thr * std)

2. A trial is marked noisy if the standard deviation of LFP samples within the trial is more than lfp_tfa_cfg.noise.std_thr times standard deviation of LFP samples across all trials. 

3. A trial is marked noisy if atleast lfp_tfa_cfg.noise.diff_N consecutive LFP derivative samples are beyond a threshold. The threshold is calculated from the mean and standard deviation of LFP derivative across all trial periods for a site. 

LFP derivative threshold = mean +/- (lfp_tfa_cfg.noise.diff_thr * std)

4. A trial is marked noisy if at any time bin of the LFP spectrogram, more than 50% of frequency bins have power beyond a threshold. The threshold is calculated from the mean and standard deviation of LFP power for each freq bin across all trials. 

LFP power threshold = mean + lfp_tfa_cfg.noise.pow_thr * std

### lfp_tfa_compute_baseline.m

Computes the LFP spectral power mean and standard deviation during baseline period of all non-noisy trials based on the given configuration

[ states_lfp, baseline ] = lfp_tfa_compute_baseline(states_lfp, lfp_tfa_cfg)

Inputs: 

  * states_lfp: structure of size (1, nsites) containing LFP data and time frequency spectrograms for all trials
  * lfp_tfa_cfg: structure containing configurations for defining the baseline period

Outputs:

  * states_lfp: same struture as input, but with an additional field 'baseline' to store the baseline power mean and standard deviation and configuration used to compute baseline power

### lfp_tfa_compute_plot_tfr.m 

Plot TFR average and evoked LFP response per site and average across sites

[cond_based_tfs] = lfp_tfa_compute_plot_tfr(states_lfp, analyse_states, cfg_condition, cfg_baseline, root_results_folder )  

Inputs: 
  * states_lfp: structure of size (1, nsites) containing LFP data and time frequency spectrograms for all trials and information about trials
  * analyse_states: cell array containing ids of states to be analyzed
  * cfg_condition: structure containing configuration of conditions to be analyzed
  * cfg_baseline: structure containing configuration for baseline normalization
  * root_results_folder: root folder to which results and plots from analysis should be saved. 

Outputs: 
  * cond_based_tfs: structure of size (1, nconditions) containing hand-space tuned TFR average for different states

## Data Structures

### ´all_states.mat´

Structure to store configurations for analyzing each state separately

Fields:

* state_ID: unique identifier for the state
* name: name of state
* description: description of state
* tplus_onset: time period after state onset until which analysis should be done.
* tminus_onset: time period before state onset from which analysis should be done.

### lfp_tfa_cfg

Main configuration for LFP time frequency analysis. This structure contains inner structures for configuring each process in the LFP analysis

Fields:
_Initial configuration_
* data_folder: (string, Required) folder containing the LFP data
* data_filepath: (string, Required) absolute path to the .mat file containing processed LFP data from Lukas' pipeline
* root_results_fldr: (string, Required) path to the folder where results will be stored
* all_states: (struct, Required) structure containing information about states, created by lfp_tfa_define_states
* maxsites: maximum number of sites to analyze
_Spectrogram calculation_
* tfr.method: (string) Method to be used for LFP time frequency spectrogram calculation
* tfr.width: (int) number of cycles for cycle-based TFS calculation
* tfr.foi: (1xN_freqbins double) midpoints of frequency bins of LFP spectrograms
* tfr.taper: (string) Taper (single or multi) to be used for spectrogram calculation
_Noise detection_
* noise.methods (1xK cell): methods to be used for noise detection 
  * 'amp': noise detection based on LFP raw amplitude
  * 'std': noise detection based on standard deviation of trialwise LFP
  * 'diff': noise detection based on LFP derivative
  * 'pow': noise detection based on LFP power
* noise.amp_thr: (int) threshold for raw LFP amplitude (in no:of standard deviations from mean LFP data across all trials)
* noise.amp_N: (int) number of consecutive raw LFP samples to be beyond the threshold to mark a trial as noisy. 
* noise.std_thr: (int) threshold for trial-wise LFP standard deviation beyond which trial is marked noisy (in multiples of standard deviation of concatenated LFP trails)
* noise.diff_thr: (int) threshold for LFP derivative (in no:of standard deviations from mean LFP derivative across all trials)
* noise.diff_N: (int) number of consecutive LFP derivative samples to be beyond the threshold to mark a trial as noisy. 
* noise.pow_thr: (int) threshold for lfp spectral power (in no:of standard deviations from mean)
* noise.results_folder: (string) path to folder to save the results
* noise.plottrials: (boolean) whether the single trials should be plotted
_baseline computation_
* baseline_ref_state: (String) reference state for baseline computation, the time period of baseline should be referred to the onset of this state. Leave '' to consider entire trial period for baseline computation
* baseline_period: (1x2 double) period [start_time(s), end_time(s)] (w.r.t. the onset of cfg_tfs.baseline_ref_state) to be considered for each trial for baseline computation. 'trial' to consider the entire trial period for baseline computation
* baseline_block: (1xM int) blocks of LFP trials to be considered for baseline power calculation
* choice_trial: (boolean) whether to consider choice trials (1) or instructed trials (1) for baseline power computation
_TFR averaging_
* add_conditions: (1xN_c struct) number of additional conditions to analyse (by combining blocks)
  * add_conditions.blocks: (string or [1xB int]) block numbers to combine, 'inactivation' to combine all inactivation blocks
* baseline_method: (string) method to be used for baseline normalization ('zscore', 'division', 'subtraction', 'relchange')

### states_lfp

Structure of size (1,nsites) containing LFP data and time frequency spectrograms for each trial for all sites of a session and information regarding the trial conditions. 

Fields: 

* session: (string) name of session analysed
* site_ID: (string) name of site
* target: (string) recorded target
* recorded_hemispace: (string, values = {'R', 'L'}) hemispace where electrodes are placed
* trials: struct of size (1, Ntrials) with information about the trial

states_lfp.trials
  * block: (double) block number
  * choice_trial: (logical) whether the trial is instructed (0) or a choice (1) trial
  * lfp_data: (1xNtimesamples double) array containing recorded LFP data for the trial
  * time: (1xNtimesamples double) array containing timestamps for LFP samples
  * fsample: (1x1 double) sampling frequency of LFP for the trial in Hz
  * tsample: (1x1 double) sampling time of LFP data in s
  * reach_hand: (string) hand used by monkey to reach target (values = {'R', 'L'})
  * reach_space: (string) space where the reach target appeared (values = {'R', 'L'})
  * hndspc_lbl: (string) reach hand-reach space combination for the trial(values = {'RH RS', 'RH LS', 'LH RS', 'LHLS'}, where 'RH RS' - right hand right space, and so on)
  * perturbation: (double) whether the trial is done before (0) or after (1) inactivation
  * tfs: (1x1 struct) containing time frequency spectrogram data for the trial
    * powspctrm: (1 x N_freqbins x N_timebins double) array containing raw power spectrogram, N_freqbins: no:of frequency bins, N_timebins: no:of time bins)
    * freq: (1 x N_freqbins double) array containing frequency values at middle of each frequency bin
    * time: (1 x N_timebins double) array containing timestamps at middle of each sliding time window
  * states: (1 x N_states struct) structure containing time information for all relevant states in the trial
    * id: (1x1 double) state identifier
    * name: (string) name of the state, should be same as that of name in all_states
    * onset_t: (1x1 double) state onset time in seconds
    * start_t: (1x1 double) time at which analysis of the state should start in seconds (should correspond to onset_t - all_states(s).tminus_onset, where s is the corresponding state index)
    * end_t: (1x1 double) time at which analysis of the state should end in seconds (should correspond to onset_t + all_states(s).tplus_onset, where s is the corresponding state index)
    * onset_s: (1x1 double) sample number corresponding to onset_t
    * start_s: (1x1 double) sample number corresponding to start_t
    * end_t: (1x1 double) sample number corresponding to onset_t
  * trial_period: (1x2 double) start and end time of trial in seconds (from start_t of first state to end_t of last state in all_states)
  * noisy: (1x1 double) indicate whether the trial is noisy (1) or not (0). 
  
* baseline_mean: (1xN_freqbins double) array containing mean LFP power for each frequency bin during the baseline period. 
* baseline_std: (1xN_freqbins double) array containing standard deviation of LFP power for each frequency bin during the baseline period. 

### baseline

Structure which stores LFP power during baseline period

Fields: 

* mean: (1xN_freqbins double) array containing mean LFP power for each frequency bin during the baseline period. 
* std: (1xN_freqbins double) array containing standard deviation of LFP power for each frequency bin during the baseline period. 
* cfg: (1x1 struct) configuration used for LFP power calculation during baseline. 

### cond_based_tfs

(1xN_conditions struct): Structure which saves the LFP spectrogram averages and average evoked LFP response for different trial conditions over different sites and average across sites

N_conditions = number of conditions

Here conditions are defined by combinations of the following information:
1. Hemispace from which the LFP is recorded (left/right)
2. Type of trial (choice/instructed)
3. Block number of LFP data
4. Whether the monkey was inactivated or not during the experiment

Fields:

* sites: (1 x N_sites struct) structure containing site wise average of condition-based spectrograms and evoked LFP responses
  * ntrials (1x4 double) number of trials for each hand-space tuning for this site
  * site_ID: (string) site identifier
  * session: (string) session name
  * site_evoked_lfp: (N_analyzedstates x 4 struct) Evoked LFP average for a site for four hand-space tunings for analysed states.
    * mean: (1xN double) array containing evoked LFP average for a time period of interest around the analysed state (N = number of samples within the time period of interest). 
    * std: (1xN double) array containing evoked LFP standard deviation for a time period of interest around the analysed state (N = number of samples within the time period of interest). 
    * time: (1xN double) array containing timestamps for the period of interest. 
    * hs_label: (string) hand-space label (values = {'RH RS', 'RH LS', 'LH RS', 'LH LS'})
    * state: (1x1 double) id of the analysed state
  * tfs_avg_site: (N_analyzedstates x 4 struct) Average power spectrogram for a site for four hand-space tunings for analysed states.
    * powspctrm: (1xKxM double) array which stores the spectrogram average for one condition for one hand space label for a period of interest around a state. (M = number of time bins within the period of interest around the state, K = number of frequency bins)
    * time: (1xM double) midpoints of timebins within the period of interest around the state
    * freq: (1xK double) midpoints of frequency bins of spectrogram
    * hs_label: (string) hand-space label (values = {'RH RS', 'RH LS', 'LH RS', 'LH LS'})
    * state: (1x1 double) id of the analysed state
* tfs_avg_session: (N_analyzedstates x 4 struct) Spectrogram average across all sites for four hand-space tunings for analysed states.
  * powspctrm: (1xKxM double) array which stores the spectrogram average for one condition for one hand space label for a period of interest around a state. (M = number of time bins within the period of interest around the state, K = number of frequency bins)
  * time: (1xM double) midpoints of timebins within the period of interest around the state
  * freq: (1xK double) midpoints of frequency bins of spectrogram
  * hs_label: (string) hand-space label (values = {'RH RS', 'RH LS', 'LH RS', 'LH LS'})
  * state: (1x1 double) id of the analysed state
* evoked_lfp_session: (N_analyzedstates x 4 struct) Evoked LFP average across all sites for a session for four hand-space tunings for analysed states.
  * mean: (1xN double) array containing evoked LFP average for a time period of interest around the analysed state (N = number of samples within the time period of interest). 
  * std: (1xN double) array containing evoked LFP standard deviation for a time period of interest around the analysed state (N = number of samples within the time period of interest). 
  * time: (1xN double) array containing timestamps for the period of interest. 
  * hs_label: (string) hand-space label (values = {'RH RS', 'RH LS', 'LH RS', 'LH LS'})
  * state: (1x1 double) id of the analysed state
  



