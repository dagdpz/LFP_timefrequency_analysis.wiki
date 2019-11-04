	lfp_tfa_plot_site_average_tfr  - compute and plot average lfp time freq
	response for different hand-space tuning and trial conditions for each site and
	across all sites of a session
	
	USAGE:
		[ session_tfs ] = lfp_tfa_plot_site_average_tfr( states_lfp, ...
		analyse_states, lfp_tfa_cfg )
	
	INPUTS:
		1. states_lfp  	- 1xM struct containing lfp data for all sites of  
		a session (M = number of sites), see lfp_tfa_process_LFP
		2. analyse_states  - cell array containing states to be
		analysed, see settings/lfp_tfa_settings_example
		3. lfp_tfa_cfg     - struct containing configuration for TFR 
			Required fields:
				session_results_fldr            - folder to which the
				results of the session should be saved
				perturbation_groups             - 1x2 cell array containing
				the blocks to be considered as pre- and post- injection
				random_seed                     - for reproducibility of
				random numbers, see rng
				mintrials_percondition          - minimum number of trials
				required per condition for considering the site for
				averaging (Condition is a combination of perturbation,
				choice, type-effector, and hand-space tuning)
				ref_hemisphere                  - reference hemispehere for
				ipsi- and contra-labeling
				diff_condition                  - trial conditions between
				which the average LFP TFR difference should be computed
				baseline_method                 - method used for baseline
				normalization ('zscore', 'relchange', 'subtraction',
				'division')
				compare.perturbations           - perturbations to compare
				(0 = pre-injection, 1 = post-injection)
	
	OUTPUTS:
		1. session_tfs    	- output structure which saves the condition-wise
					average tfs for the specified periods around the 
					states analysed
			Fields:
			sites       - 1xN struct containing condition-wise average tfs 
						across trials from a single site
			session_avg - 1xT struct containing condition-wise average tfs 
						averaged across muliple sites in a target area in
						one session (T = number of target areas)
						
		
	REQUIRES:	lfp_tfa_compare_conditions, lfp_tfa_get_condition_trials, 
	lfp_tfa_get_combined_tfs, lfp_tfa_get_state_tfs, 
	lfp_tfa_compute_difference_condition_tfr
	
	See also settings/lfp_tfa_settings_example, lfp_tfa_define_settings, 
	lfp_tfa_process_lfp, lfp_tfa_compute_difference_condition_tfr, 
	lfp_tfa_plot_site_evoked_LFP, lfp_tfa_plot_site_powspctrum, 
	lfp_tfa_plot_hs_tuned_tfr_multiple_img