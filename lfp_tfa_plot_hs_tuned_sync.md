	lfp_tfa_plot_hs_tuned_sync  - Plots the LFP-LFP phase synchronization
	spectrogram averages for different hand-space conditions to be compared
	
	USAGE:
	lfp_tfa_plot_hs_tuned_sync( avg_tfr, lfp_tfa_cfg, plottitle, results_file )
	lfp_tfa_plot_hs_tuned_sync( avg_tfr, lfp_tfa_cfg, plottitle, results_file, 'cmap', 'bluewhitered' )
	lfp_tfa_plot_hs_tuned_sync( avg_tfr, lfp_tfa_cfg, plottitle, results_file, 'cmap', 'bluewhitered', 'imscale', [-0.3 0.3] )
	lfp_tfa_plot_hs_tuned_sync( avg_tfr, lfp_tfa_cfg, plottitle, results_file, 'cmap', 'bluewhitered', 'imscale', [-0.3 0.3], 'significant', true )
	
	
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
		varargin        - comma separated name-value pairs indicating the following
                    'cmap'         - colormap to be used (default = 'jet', can be any 
		                   standard colormap additionally supported is 'bluewhitered')
		    'imscale'      - image scale to be used (1x2 double)
		    'significant'  - flag indicating whether to plot only time-freq bins
				   with significant difference between conditions
	
	REQUIRES:	bluewhitered, export_fig
	
	See also settings/lfp_tfa_settings_example, 
	lfp_tfa_sitepair_averaged_sync, lfp_tfa_avg_sessions_sync
	lfp_tfa_avg_sitepairs_sync, bluewhitered, colormap