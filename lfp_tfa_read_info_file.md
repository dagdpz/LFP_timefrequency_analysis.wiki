    lfp_tfa_read_info_file - Function to read the file containing information
	about the sessions being analysed (for future use)
	
	USAGE:
		usable_sites_table  = lfp_tfa_read_info_file( cfg );
	
	INPUTS:
		cfg                     - settings for reading the info file
		Required Fields: see lfp_tfa_settings_v1
			1. info_filepath    - absolute path to the info excel file
			2. use_datasets     - which datasets to use
	
	OUTPUTS:
		usable_sites_table      - table containing all entries from the
			info excel file for which entry 'Set' is equal to one of the
			specified values in cfg.use_datasets and entry 'Usable' is 1. 
	
	REQUIRES:	
	
	See also settings/lfp_tfa_settings_example