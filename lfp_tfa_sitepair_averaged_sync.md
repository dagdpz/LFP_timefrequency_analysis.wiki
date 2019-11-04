	lfp_tfa_sitepair_averaged_sync  - compute and plot the condition-wise average
	LFP-LFP phase synchronization spectrogram during a specifed time window
	of interest averaged across different trials which satisfy given 
	conditions (A condition is a combination of
	perturbation/choice/type-effector/hand-space tuning). This function calls
	the ft_connectivityanalysis funtion of FieldTrip toolbox to calculate the
	LFP-LFP phase synchronization spectrogram from the LFP-LFP cross power 
	spectra
	
	USAGE:
		[sitepair_sync] = lfp_tfa_sitepair_averaged_sync( ... 
		sitepair_crosspow, site_conditions, lfp_tfa_cfg )
	
	INPUTS:
		sitepair_crosspow  	- struct containing LFP-LFP cross power
						spectrum for a pair of sites. i.e., the output
						of lfp_tfa_compute_sitepair_csd
		
		site_conditions     - strcuture containing the trial conditions to 
						be analysed (Condition is a combination of
						perturbation/choice/type-effector/hand-space
						tuning)
		
		lfp_tfa_cfg         - struct containing configuration for sync
							calculation
			Required fields:
				analyse_lfp_folder      - root folder under which the
				results of LFP-LFP sync should be saved. The results of the
				session will be saved in a sub-folder
				[sitepair_crosspow.session, '/Condition_based_Sync'] under
				this root folder
				mintrials_percondition  - minimum number of trials
				required per condition for considering the site for
				averaging
				analyse_states          - cell array containing states and 
				time windows to analyse 
				ref_hemisphere          - reference hemisphere ('R'/'L')
				for ipsi- and contra- hand-space labeling
				sync.measure            - measure to be used for LFP-LFP
				synchronization (Can only be 'ppc' for now). This setting 
				is used by the ft_connectivityanalysis routine of the 
				FieldTrip toolbox to calculate the LFP-LFP phase synchronization
				diff_condition          - conditions between which
				difference in LFP-LFP sync should be computed and plotted
	
	OUTPUTS:
		sitepair_sync  	- condition-wise LFP-LFP sync average for the 
						specified time window around the specified states
						(events) across trials for a given site pair
	
	REQUIRES:	lfp_tfa_get_condition_trials, ft_connectivityanalysis,
	lfp_tfa_compute_diff_condition_tfsync, lfp_tfa_plot_hs_tuned_sync
	
	See also settings/lfp_tfa_settings_example, ft_connectivityanalysis, 
	lfp_tfa_compute_sitepair_csd, lfp_tfa_compute_diff_condition_tfsync, 
	lfp_tfa_plot_hs_tuned_sync, lfp_tfa_sitepair_averaged_syncspctrm