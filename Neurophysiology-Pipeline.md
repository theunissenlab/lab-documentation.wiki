The neurophysiological pipeline is organized by a sequence Tasks that generate a sequence of Targets.  The Targets are the output product.  The pipeline is run using with Luigi, a python framework that organizes the dependency structure of the pipeline steps.

Data is recorded continuously but is broken up into separate files containing 90 minute chunks (**sessions**) containing raw electrode and microphone inputs; files at this stage are a manageable ~12GB each. The majority of the filesize is due to 18 channels (16 electrode, 2 microphone) sampled at 30kHz for 90 minutes, stored as 32-bit floats (2.9 billion datapoints). Once putative spikes have been extracted from the electrode data, those 16 channels can be dropped and will allow us to merge continuous sessions.

Multiple sessions recorded at one site continuously are merged together once putative spikes are extracted from the electrode data and the electrode trace can be dropped, forming a chunk of variable length (**site**). One **site** will be derived from data from multiple sessions concatenated and appropriately offset.  

## Data Pipeline

![Data Pipeline Diagram](https://github.com/theunissenlab/lab-documentation/blob/master/pipeline-diagram.png)

## Session Processing

### Params
1. RHD file (16 elec channels + 2 mic channels, 90 min)
1. Pyoperant Files (CSV files that contain stimuli and times)
1. Stimuli (Wav files of the stimuli used for playback)

### Steps
1. RHD file converted to NIX file (1 segment, 90 mins)
1. NIX file converted to segmented pickle file (up to 1080 segments, 5s per segment)
1. NIX file and Pyoperant files combined to form .npy file with vocal periods and times
1. Segmented pickle file filtered to filtered pickle file.
1. Filtered pickle file electrode channels thresholded to create putative spikes for each channel; electrode traces dropped.

## Site Processing

### Params
1. Session ids (reference to sessions that will be combined)
1. Time offsets (mapping between session ids and the time in seconds to offset the data relative to the first session)

### Steps
1. Combine thresholded neo blocks into a single neo block spanning the duration of all the sessions
1. Combine the vocal period .npy files for all sessions into a single .npy file with all vocal periods
1. Sort data into putative units
1. Segment data according to vocal periods
1. Write final output file to NIX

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