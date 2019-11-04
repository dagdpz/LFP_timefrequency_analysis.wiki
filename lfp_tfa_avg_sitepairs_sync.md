	lfp_tfa_avg_sitepairs_sync  - Condition-based LFP-LFP phase synchronization
	average across many sitepair averages (A sitepair average is an
	average across multiple trials recorded in two sites)
	
	USAGE:
		[results_fldr, sessions_avg] = lfp_tfa_avg_sitepairs_sync(sessions_info,
			lfp_tfa_cfg)
		[results_fldr, sessions_avg] = lfp_tfa_avg_sitepairs_sync(sessions_info,
			lfp_tfa_cfg, results_folder)
	
	INPUTS:
		sessions_info   - 1xM struct containing information about the sessions
		to be analysed, see lfp_tfa_define_settings
		Required fields: 
			lfp_sync_results_fldr - absolute path to the folder containing LFP-LFP
			phase synchronization averages of different sitepairs within
			a session, see output of lfp_tfa_sitepair_averaged_sync
		lfp_tfa_cfg     - struct containing the required settings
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
                        7. plot_significant         - flag indicating whether
                        to plot only significantly different time-freq bins
	OUTPUTS:
		result_matfile  - absolute path to the file where the LFP-LFP sync
		average across multiple sessions would be stored
		sitepairs_avg   - structure containing LFP-LFP sync average across
		multiple sitepair averages
	
	REQUIRES:	lfp_tfa_plot_hs_tuned_sync, lfp_tfa_compute_diff_condition_tfsync
	
	See also settings/lfp_tfa_settings_example, lfp_tfa_define_settings, 
	lfp_tfa_compare_conditions, lfp_tfa_sitepair_averaged_sync
	lfp_tfa_compute_diff_condition_tfsync, lfp_tfa_plot_hs_tuned_sync
	lfp_tfa_avg_sessions_sync