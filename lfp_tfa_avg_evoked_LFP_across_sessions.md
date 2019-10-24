    lfp_tfa_avg_evoked_LFP_across_sessions  - Condition-based evoked LFP response
	grand average of averages across all sites within a session
	
	USAGE:
		sessions_avg = lfp_tfa_avg_evoked_LFP_across_sessions(lfp_evoked, lfp_tfa_cfg)
	
	INPUTS:
		lfp_evoked		- struct containing the condition-based evoked LFP 
						response average across all sites of each session 
						analysed, i.e., the output of 
						lfp_tfa_plot_site_evoked_LFP.m
		Required Fields:
			session.session_avg - 1xN struct containing condition-based
			average evoked LFP response for N sessions (session_avg =
			Average of site averages for one session)
		lfp_tfa_cfg     - struct containing the required settings
		Required Fields:
			1. conditions          - trial conditions to compare, see
			lfp_tfa_settings.m and lfp_tfa_compare_conditions.m
			2. root_results_fldr   - root folder where results are
			saved. Results will be saved under 
			[lfp_tfa_cfg.root_results_fldr ...
			'/Avg_across_sessions/LFP_Evoked']
			3. compare.targets     - targets to compare, see lfp_tfa_settings.m
			4. ref_hemisphere      - reference hemisphere for contra-
			and ipsi- labelling, see settings/lfp_tfa_settings_example.m
	OUTPUTS:
		sessions_avg    - structure containing condition-based evoked LFP
		response averaged across multiple sessions
	
	REQUIRES:	lfp_tfa_plot_evoked_lfp
	
	See also lfp_tfa_define_settings, lfp_tfa_compare_conditions, 
	lfp_tfa_plot_site_evoked_LFP