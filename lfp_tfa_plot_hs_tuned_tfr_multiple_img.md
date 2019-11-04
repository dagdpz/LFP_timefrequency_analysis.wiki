	lfp_tfa_plot_hs_tuned_tfr_multiple_img  - Plots the LFP time frequency spectrogram 
	averages for different hand-space conditions to be compared
	
	USAGE:
	lfp_tfa_plot_hs_tuned_tfr_multiple_img( avg_tfr, lfp_tfa_cfg, plottitle, results_file )
	lfp_tfa_plot_hs_tuned_tfr_multiple_img( avg_tfr, lfp_tfa_cfg, plottitle, results_file, cm )
	lfp_tfa_plot_hs_tuned_tfr_multiple_img( avg_tfr, lfp_tfa_cfg, plottitle, results_file, cm, true )
	
	
	INPUTS:
		avg_tfr         - average LFP time frequency response for different
		hand-space conditions to be compared
		lfp_tfa_cfg     - struct containing the required settings
			Required Fields: see settings/lfp_tfa_settings_example
				1. baseline_method             - method used for baseline
				normalization
				2. compare.reach_hands          - hand labels to compare
				3. compare.reach_spaces         - space labels to compare
		plottitle       - title for the plot
		results_file    - path to filename to store the resulting image
		varargin        - colormap to be used (default = 'jet', can be any 
						standard colormap additionally supported is 'bluewhitered')
						- flag to indicate if only significant difference
						bins should be plotted
	
	REQUIRES:	bluewhitered, export_fig
	
	See also settings/lfp_tfa_settings_example, lfp_tfa_plot_site_average_tfr, 
	lfp_tfa_avg_tfr_across_sessions, lfp_tfa_avg_tfr_across_sites, 
	bluewhitered, colormap, lfp_tfa_compute_difference_condition_tfr