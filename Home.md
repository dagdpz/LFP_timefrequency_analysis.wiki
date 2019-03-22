Welcome to the LFP_timefrequency_analysis wiki!

# LFP time frequency analysis

This document walks through the time frequency analysis pipeline for LFP. It focuses on the settings, process flow and organization of data structures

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