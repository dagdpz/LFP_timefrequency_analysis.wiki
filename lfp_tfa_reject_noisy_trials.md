    lfp_tfa_reject_noisy_trials  - marks noisy lfp trials based on threshold 
    values of LFP power, raw lfp amplitude and raw lfp derivative
    
    USAGE:
        [site_lfp] = lfp_tfa_reject_noisy_lfp_trials( site_lfp, cfg_noise )
    
    INPUTS:
        site_lfp         - struct containing trial-wise LFP power
              		 spectrograms, see lfp_tfa_process_lfp, 
                         lfp_tfa_compute_site_tfr
	cfg_noise        - configuration for noise rejection, see
		         lfp_tfa_cfg.noise in settings/lfp_tfa_settings_example
            methods      : methods to be used for noise rejection ('raw',
                         'diff', 'std', 'pow')
            amp_thr      : threshold for lfp raw amplitude (no of stdev)
            amp_N        : n consecutive samples beyond the raw amplitude 
            threshold to be considered as noisy
            std_thr      : threshold for trial-wise stdev compared to stdev
                         of all trials
            diff_thr     : threshold for lfp derivative (no of stdevs)
            diff_N       : n consecutive samples beyond the lfp derivative 
                         threshold to be considered as noisy
            pow_thr      : threshold for lfp spectral power (no of stdevs)
            results_folder: root folder to save output plots and results

    OUTPUTS:
        site_lfp      - same as input struct site_lfp, but with an
                      additional field which marks noisy trials
    
    See also settings/lfp_tfa_settings_example, lfp_tfa_process_lfp,
    lfp_tfa_compute_site_tfr