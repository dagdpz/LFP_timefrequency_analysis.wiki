	lfp_tfa_compute_diff_condition_tfsync - function to compute the difference
	of LFP-LFP phase synchronization averages between different conditions
	
	USAGE:
	diff_sync = lfp_tfa_compute_diff_condition_tfsync( sitepair_sync,
		diff_condition)
	diff_sync = lfp_tfa_compute_diff_condition_tfsync( sitepair_sync,
		diff_condition, stat_test, lfp_tfa_cfg )
	
	INPUTS:
		1. sitepair_sync   - struct containing the LFP-LFP phase sync 
		spectrogram averages for different conditions as average for single
		sitepair, or average across sitepairs within single or multiple sessions
		see lfp_tfa_sitepair_averaged_sync,
		lfp_tfa_avg_sitepairs_sync, lfp_tfa_avg_sessions_sync
		2. diff_condition  - the conditions between which difference has to be
		calculated, see settings/lfp_tfa_settings_example
		3. stat_test       - flag which indicate whether to perform a statistical significance
		test of differences, set to true while computing difference of
		averages across sitepair averages of multiple sessions
		4. lfp_tfa_cfg     - struct containing the required settings (required
		only if stat_test = true), see settings/lfp_tfa_settings_example
		Required fields:
			fd_rate: Desired false discovery rate
			fdr_method: method to be used for statistical significance test
	
	OUTPUTS:
		1. diff_sync       - struct containing the LFP-LFP sync spectrum
		difference average between different conditions
	
	REQUIRES: fdr_bh
	
	See also lfp_tfa_sitepair_averaged_sync, lfp_tfa_avg_sitepairs_sync, 
	lfp_tfa_avg_sessions_sync, fdr_bh