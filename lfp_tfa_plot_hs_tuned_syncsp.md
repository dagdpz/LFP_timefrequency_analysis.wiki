	lfp_tfa_plot_hs_tuned_syncsp  - Plots the LFP-LFP phase sync spectrum 
	averages for different hand-space conditions to be compared
	
	USAGE:
	lfp_tfa_plot_hs_tuned_syncsp( avg_hs_tuned_syncsp, lfp_tfa_cfg, ...
		plottitle, results_file )
	
	INPUTS:
		avg_hs_tuned_syncsp     - average LFP-LFP sync spectrum for 
		different hand-space conditions to be compared
		lfp_tfa_cfg      - struct containing the required settings
			Required Fields: see settings/lfp_tfa_settings_example
				1. analyse_epochs - epochs to be analysed
				2. compare.reach_hands          - hand labels to compare
				3. compare.reach_spaces         - space labels to compare
		plottitle       - title for the plot
		results_file    - path to filename to store the resulting image
	
	REQUIRES:	export_fig
	
	See also settings/lfp_tfa_settings_example, 
	lfp_tfa_sitepair_averaged_syncspctrm, colormap, export_fig
	lfp_tfa_avg_sessions_syncspctrm, lfp_tfa_avg_sitepairs_syncspctrm