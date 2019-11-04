	lfp_tfa_plot_site_evoked_LFP  - computes and plots average evoked LFP for
	different trial conditions for each site and across all sites
	of a session (Condition is a combination of
	perturbation/choice/type-effector/hand-space tuning)
	
	USAGE:
		[ session_evoked ] = lfp_tfa_plot_site_evoked_LFP( sites_lfp, analyse_states, lfp_tfa_cfg ) 
	
	INPUTS:
		1. sites_lfp     	- 1xN struct containing raw lfp data for all sites of a 
		session, see lfp_tfa_process_lfp 
		2. analyse_states  - cell array containing states to be
		analysed and corresponding time windows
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
				mintrials_percondition          - minimum number of trials
				required per condition for considering the site for
				averaging
	
	OUTPUTS:
		1. session_evoked	- output structure which saves the condition-wise
					average evoked for the specified periods around the 
					states analysed
			Fields:
			sites       - 1xN struct containing condition-wise average evoked 
						across trials from a single site
			session_avg - 1xT struct containing condition-wise average evoked 
						averaged across muliple sites in a target area in
						one session (T = number of target areas)
		
	REQUIRES:	lfp_tfa_compare_conditions, lfp_tfa_get_condition_trials, 
	lfp_tfa_get_combined_evoked_lfp, lfp_tfa_get_state_evoked_lfp,
	lfp_tfa_plot_evoked_lfp
	
	See also lfp_tfa_process_lfp, lfp_tfa_compare_conditions, 
	lfp_tfa_plot_evoked_lfp, lfp_tfa_plot_site_average_tfr,
	lfp_tfa_plot_site_powspctrum