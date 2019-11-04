	lfp_tfa_plot_site_powspctrum  - calculate and plot the average lfp power spectrum for
	different trial conditions for each site and across sites for a session
	(Condition is a combination of
	perturbation/choice/type-effector/hand-space tuning)
	
	USAGE:
		[ session_pow ] = lfp_tfa_plot_site_powspctrum( states_lfp, lfp_tfa_cfg )
	
	INPUTS:
		1. states_lfp  	- 1xN structure containing processed lfp data for all
		sites of one session (N=number of sites), see lfp_tfa_process_lfp
		2. lfp_tfa_cfg     - struct containing configuration for LFP TFR analysis 
			Required fields: see settings\lfp_tfa_settings_example
				session_results_fldr            - folder to which the
				results of the session should be saved
				perturbation_groups             - 1x2 cell array containing
				the blocks to be considered as pre- and post- injection
				mintrials_percondition          - minimum number of trials
				required per condition for considering the site for
				averaging
				analyse_epochs                  - epochs to analyse 
				ref_hemisphere                  - reference hemispehere for
				ipsi- and contra-labeling
				
	OUTPUTS:
		1. session_pow	- output structure which saves the condition-wise
				average LFP power spectra for the specified epochs
			Fields:
			sites       - 1xN struct containing condition-wise average LFP spectra 
						across trials from a single site
			session_avg - 1xT struct containing condition-wise average LFP spectra 
						averaged across muliple sites in a target area in
						one session (T = number of target areas)
	
	REQUIRES:	lfp_tfa_compare_conditions, lfp_tfa_get_condition_trials,
	lfp_tfa_plot_hs_tuned_psd_2 
	
	See also lfp_tfa_process_lfp, settings/lfp_tfa_settings_example,
	lfp_tfa_compare_conditions, lfp_tfa_plot_hs_tuned_psd_2