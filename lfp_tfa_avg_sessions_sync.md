	lfp_tfa_avg_sessions_sync  - Condition-based LFP-LFP phase synchronization
	average across many session averages (A session average is inturn an
	average across multiple sitepairs recorded simultaneously in a session)
	
	USAGE:
		[results_fldr, sessions_avg] = lfp_tfa_avg_sessions_sync(sessions_info,
		lfp_tfa_cfg)
	[results_fldr, sessions_avg] = lfp_tfa_avg_sessions_sync(sessions_info,
		lfp_tfa_cfg, results_folder)
	
	INPUTS:
		sessions_info   - 1xM struct containing information about the sessions
						to be analysed, see lfp_tfa_define_settings
		Required fields: 
			avg_sync_results 	- absolute path to the file containing LFP-LFP
			phase synchronization average results for all sitepairs within
			a session, see output of lfp_tfa_avg_sitepairs_sync 
			lfp_tfa_cfg     	- struct containing the required settings
			Required Fields:
				1. conditions               - trial conditions to compare, 
				see settings/lfp_tfa_settings_example.m and
				lfp_tfa_compare_conditions.m
				2. root_results_fldr        - root folder where results are
				saved. Results will be stored under 
				[lfp_tfa_cfg.root_results_fldr
				'/Avg_across_sessions/LFP-LFP Sync']
				3. compare.target_pairs     - targets to compare, see
				settings/lfp_tfa_settings_example
				4. analyse_states           - time windows of interest, see
				settings/lfp_tfa_settings_example
				5. diff_condition           - conditions to be compared, a
				difference spectrogram will be calculated between these
				conditions, see settings/lfp_tfa_settings_example
				6. ref_hemisphere           - reference hemisphere for 
				contra- and ipsi- labelling, see
				settings/lfp_tfa_settings_example
	OUTPUTS:
		results_fldr   - folder where the LFP-LFP sync average across
		multiple sessions would be stored
		Fields: 
			sessions_avg   - structure containing LFP-LFP sync average across
			multiple sessions
	
	REQUIRES:	lfp_tfa_plot_hs_tuned_sync, lfp_tfa_compute_diff_condition_tfsync
	
	See also settings/lfp_tfa_settings_example, lfp_tfa_define_settings, 
	lfp_tfa_compare_conditions, lfp_tfa_sitepair_averaged_sync
	lfp_tfa_compute_diff_condition_tfsync, lfp_tfa_plot_hs_tuned_sync,
	lfp_tfa_avg_sitepairs_sync