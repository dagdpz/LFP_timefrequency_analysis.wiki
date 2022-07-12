The origin of these files: https://github.com/dagdpz/spike_analysis

see [lfp_tfa_global_define_states](https://github.com/dagdpz/LFP_timefrequency_analysis/blob/master/lfp_tfa_global_define_states.m)

``` matlab
load('Y:\Projects\PPC_pulv_eye_hand\ephys\MIP_dPul_inj_working_post_sfn_SF\sites_Linus_20170622.mat')

>> sites

sites = 

1x9 struct array with fields:

    site_ID
    target % e.g. LIP_l, LIP_r
    grid_x
    grid_y
    electrode_depth
    trial

sites(1).trial(1)

ans = 

                type: 4 % -> monkeypsych types (trial type, for memory saccade 3)
            effector: 4 % -> monkeypsych (0 for saccade only)
          reach_hand: 2 % -> monkeypsych (0 for saccade only)
              choice: 1 % (0/1)
             success: 0 % (0/1)
             fix_pos: 0.0000 - 6.0000i % x and y
             tar_pos: 12.2567 + 4.2846i % x and y
    trial_onset_time: 0.1160 % onset of state 2 relative to the start of the monkeypsych run [Lukas test]
           time_axis: [1x559 single] % for eye position [NOT USED]
        states_onset: [-0.5570 0 0.7003 1.6839 2.0002 2.5168 2.5337 NaN NaN 2.5168 5.2287] % relative to state 2
              states: [1 2 3 6 8 19 50 62 63 90 98] % "special states" added to "standard states": , state 6 is cue on, need any trial start and trial end, as defined in settings
                date: 20170622
               block: 1
                 run: 1
                   n: 1 % trial number in this specific run
           completed: 0 % always 1 for success
             cue_pos: NaN
           cue_shape: NaN
         TDT_LFPx_SR: 1.0173e+03 % for Caltech data 1000
     TDT_LFPx_tStart: -0.5574 % relative to state 2, set 0 for Caltech data
             dataset: 31 % [NOT USED]
        perturbation: 0
                 LFP: [1x5433 single] % on timeaxis starting with TDT_LFPx_tStart, relative to state 2

```