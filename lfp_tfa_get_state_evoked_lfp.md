	lfp_tfa_get_state_evoked_lfp - Function to get the evoked LFP average 
	across trials in a time window of interest around a givem state (event)
	
	USAGE:
		state_evoked_lfp = lfp_tfa_get_state_evoked_lfp(trials_lfp, state)
	
	INPUTS:
		1. trials_lfp    - struct containing LFP signal for different trials
		(which usually satisfy a trial condition, see
		lfp_tfa_plot_site_evoked_LFP and lfp_tfa_get_condition_trials)
		2. state         - 1x5 cell array containing the information about the 
		state (event) which should be analysed, see
		settings/lfp_tfa_settings_example (same as one row of
		lfp_tfa_cfg.analyse_states)
	
	
	OUTPUTS:
		1. state_evoked_lfp     - structure containing evoked LFP average 
		across trials in a time window of interest around a givem state
	
	REQUIRES:	
	
	See also settings/lfp_tfa_settings_example, lfp_tfa_get_condition_trials,
	lfp_tfa_site_evoked_LFP