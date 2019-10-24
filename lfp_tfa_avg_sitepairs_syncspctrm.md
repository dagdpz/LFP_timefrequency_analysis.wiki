	lfp_tfa_avg_sitepairs_syncspctrm  - Condition-based LFP-LFP phase synchronization
	spectral average across many sitepair averages (A sitepair average is inturn an
	average across multiple trials recorded in a pair of sites)
	
	USAGE:
		[result_matfile, sitepairs_avg] = lfp_tfa_avg_sessions_syncspctrm
			(sessions_info, lfp_tfa_cfg)
		[result_matfile, sitepairs_avg] = lfp_tfa_avg_sessions_syncspctrm
			(sessions_info, lfp_tfa_cfg, results_folder)
	
	INPUTS:
		sessions_info   - 1xM struct containing information about the sessions
		to be analysed, see output of lfp_tfa_define_settings
		Required fields: 
			lfp_syncspctrm_results_fldr - absolute path to the folder containing LFP-LFP
			phase synchronization spectral average results for each of the sitepairs within
			a session, see lfp_tfa_sitepair_averaged_syncspctrm 
		lfp_tfa_cfg     - struct containing the required settings
		Required Fields:
			1. conditions               - trial conditions to compare, 
			see settings/lfp_tfa_settings_example.m and
			lfp_tfa_compare_conditions.m
			2. root_results_fldr        - root folder where results are
			saved. Results will be stored under 
			[lfp_tfa_cfg.root_results_fldr
			'/Avg_across_sessions/LFP-LFP Syncspectrum']
			3. compare.target_pairs     - targets to compare, see
			settings/lfp_tfa_settings_example
			4. analyse_epochs           - epochs of interest, see
			settings/lfp_tfa_settings_example
			5. ref_hemisphere           - reference hemisphere for 
			contra- and ipsi- labelling, see
			settings/lfp_tfa_settings_example
	OUTPUTS:
		result_matfile   - absolute path to the file where the LFP-LFP sync
		spectral average across multiple sitepairs would be stored
		sitepairs_avg   - structure containing LFP-LFP sync spectral average across
		multiple sitepair averages
	
	REQUIRES:	lfp_tfa_plot_hs_tuned_syncsp
	
	See also settings/lfp_tfa_settings_example, lfp_tfa_define_settings, 
	lfp_tfa_compare_conditions, lfp_tfa_sitepair_averaged_syncspctrm
	lfp_tfa_plot_hs_tuned_syncsp, lfp_tfa_avg_sessions_syncspctrm