    lfp_tfa_process_LFP - function to read in the trial-wise LFP data for all
    sites recorded in a session, compute the LFP time frequency spectrogram,
    detect the noisy trials, and compute site-wise baseline power
    
    USAGE:
    	session_info = lfp_tfa_process_LFP( session_info, lfp_tfa_cfg )
    
    INPUTS:
        session_info        - structure containing information about the
                            session to be processed, see 
                            settings/lfp_tfa_settings_example
           Required fields:
               Input               - path to the file which contains the
                                   trial-wise LFP data for all sites recorded
                                   in a session 
               proc_results_folder - folder where the results has to be
                                   stored, see lfp_tfa_define_settings
        lfp_tfa_cfg         - structure containing configurations for
                            reading LFP data and calculating spectrograms, see
                            settings/lfp_tfa_settings_example 
           Required fields: 
               ref_hemisphere          - reference hemisphere ('R'/'L') for ipsi-
                                       and contra- hand and space labeling
               trialinfo.start_state   - the ID of the state(event) which
                                       marks the beginning of a trial, see
                                       lfp_tfa_global_states
               trialinfo.ref_tstart    - the offset from the onset of
                                       trialinfo.start_state to be considered
                                       as start time of a trial
               trialinfo.end_state     - the ID of the state(event) which
                                       marks the end of a trial, see
                                       lfp_tfa_global_states
               trialinfo.ref_tend      - the offset from the onset of
                                       trialinfo.start_state to be considered
                                       as end time of a trial
               noise                   - settings for noisy trial detection,
                                       see lfp_tfa_reject_noisy_lfp_trials for
                                       more details
               analyses                - which kind of analyses should be
                                       performed on LFP, (Should be a
                                       combination of 'tfs', 'evoked', 'pow',
                                       'sync' and 'syncsp')
    
     OUTPUTS:
         session_info            - same as input structure session_info
    		
     REQUIRES: lfp_tfa_compute_site_tfr, lfp_tfa_reject_noisy_lfp_trials,
     lfp_tfa_compute_site_baseline, lfp_tfa_compute_sitepair_csd
    
     See also settings/lfp_tfa_settings_example, lfp_tfa_define_settings,
     lfp_tfa_global_states, lfp_tfa_reject_noisy_lfp_trials,
     lfp_tfa_compute_site_baseline 