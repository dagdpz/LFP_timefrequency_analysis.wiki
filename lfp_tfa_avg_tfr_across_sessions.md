	lfp_tfa_avg_tfr_across_sessions  - Condition-based LFP time frequency
	response average across many session averages (A session average is
	the LFP TFR average across site averages recorded in a session. A site
	the LFP TFR average across multiple trials recorded at a site in a session)
	
	USAGE:
		sessions_avg = lfp_tfa_avg_tfr_across_sessions(lfp_tfr, lfp_tfa_cfg)
	
	INPUTS:
		lfp_tfr     	- struct containing the condition-based LFP time freq spectrogram for
		indiviual sites, i.e., the output of lfp_tfa_plot_site_average_tfr.m
		Required Fields:
			session.session_avg - session is a 1xM struct (M is the
			number of sessions) and session_avg is a 1xK struct (K is
			the number of target areas) containing average LFP TFR 
			results for a session
		lfp_tfa_cfg     - struct containing the required settings
		Required Fields:
			1. conditions          - trial conditions to compare, see
			lfp_tfa_settings.m and lfp_tfa_compare_conditions.m
			2. root_results_fldr   - root folder where results are
			saved. Results will be saved under 
			[lfp_tfa_cfg.root_results_fldr ...
			'/Avg_across_sessions/LFP_TFR']
			3. compare.targets     - targets to compare, see lfp_tfa_settings.m
			4. ref_hemisphere      - reference hemisphere for contra-
			and ipsi- labelling, see settings/lfp_tfa_settings_example.m
	OUTPUTS:
		sessions_avg    - structure containing condition-based LFP
		spectrogram response averaged across multiple session averages
	
	REQUIRES:	lfp_tfa_plot_hs_tuned_tfr_multiple_img, 
	lfp_tfa_compute_difference_condition_tfr
	
	See also settings/lfp_tfa_settings_example, lfp_tfa_define_settings, 
	lfp_tfa_compare_conditions, lfp_tfa_plot_site_average_tfr, 
	lfp_tfa_compute_difference_condition_tfr,
	lfp_tfa_plot_hs_tuned_tfr_multiple_img, lfp_tfa_avg_tfr_across_sites