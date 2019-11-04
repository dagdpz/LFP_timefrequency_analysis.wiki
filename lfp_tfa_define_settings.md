	lfp_tfa_define_settings - Function to define LFP time frequency analysis settings 
	
	USAGE:
		lfp_tfa_cfg = lfp_tfa_define_settings(settings_filepath)
	
	INPUTS:
		settings_filepath         - absolute path to the matlab script file
		where LFP TFA settings are defined, see
		settings/lfp_tfa_settings_example
	
	OUTPUTS:
			lfp_tfa_cfg               - structure containing all settings
	
	REQUIRES:	lfp_tfa_read_info_file, lfp_tfa_compare_conditions,
	
	
	See also settings/lfp_tfa_settings_example, lfp_tfa_read_info_file, 
	lfp_tfa_compare_conditions, lfp_tfa_mainscript