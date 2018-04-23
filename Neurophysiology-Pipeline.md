The neurophysiological pipeline is organized by a sequence Tasks that generate a sequence of Targets.  The Targets are the output product.  The pipeline is run using with Luigi, a python framework to

**Three Initial Inputs**
1. RHD file: 
* 16 elec channels
* 2 mic channels
These are set to be 90 minutes of recording time ~ 10Gigs
1. Pyoperant Files:
* CSV files that contain stimuli and times.
1. Stimuli:
* Wav files of the stimuli used for playback.

**Tasks:**
1. _RHD to NIX:_ Changing the format to Neo (5 mins)
1. _Detect Sound Segments_ (5 mins).  Generates segments.npy
1. _Segment in 5s chunks_ so that the next step is maneagable.  Generates a pkl files.
1. _Filtering_: Create LFP, Noise reduction on high-pass, Identifying regions of high-noise to be ignored. This takes about 6 hours.  The resampling for the LFP is slow.  Generates filtered.pkl.
1. _Thresholding_. Identifying spike times per channel.
1. _Collect Waveforms_: times and waveforms in .npy
1. _Spike sorting_:  Spike sorting includes clustering, cluster merging, manually linking clusters over time. Output for each unit: times and waveforms (npy).
1. _Resegment_ to generate neo file that has Spike Sorted and Segmented data.  Stored as a pkl file or ultimately a NIX file. The audio segmented data should have informations on vocal categories and also perform motif alignment.

TO DO:
automatic link between rhd and csv
Makeing filtering fast.
better algorithms to link spike clusters
write end file to NIS.
Vocal categorization and motif alignment