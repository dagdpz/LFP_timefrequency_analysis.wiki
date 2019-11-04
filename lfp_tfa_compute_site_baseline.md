     lfp_tfa_compute_site_baseline - Computes mean and standard deviation of
     LFP power for a site for each frequency during the defined baseline period
     for different perturbation and choice conditions

     USAGE:
        site_lfp = lfp_tfa_compute_baseline_power( site_lfp, session_info, lfp_tfa_cfg)

     INPUTS:
        site_lfp        - struct containing LFP time frequency spectrogram 
        average for a site. i.e., the output of lfp_tfa_compute_site_tfr
        session_info    - struct containing information about the session
        being analysed, see settings/lfp_tfa_settings_example
           Required fields:
               Preinj_blocks - blocks to be considered as pre-injection,
               can be an integer or integer array
               Postinj_blocks - blocks to be considered as post-injection,
               can be an integer, integer array, 'all' or 'allbutfirst'
        lfp_tfa_cfg      - settings for baseline computation, see 
        settings/lfp_tfa_settings_example
           Required Fields: 
               1. compare.perturbations    - perturbation conditions to be
               compared, see settings/lfp_tfa_settings_example
               2. baseline_refstate           - reference state for baseline
               3. baseline_period             - period around the reference state to be
               considered for baseline computation
      OUTPUTS:
	site_lfp         - structure containing mean and standard deviation
	of LFP power at each frequency of interest for different
	perturbation and choice conditions
           Relevant Fields:
               baseline.pow_mean   - mean LFP spectral power during the
               baseline period
               baseline.pow_std    - standard deviation of  LFP spectral power in baseline
               period

 See also lfp_tfa_compute_site_tfr, lfp_tfa_process_lfp, 
 settings/lfp_tfa_settings_example