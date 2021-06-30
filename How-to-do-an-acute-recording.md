Using the computer running Windows 7 on the cart that usually lives in 131:
Turn on the Intan USB board (plug it in). Put an amplifier/digitizer/headstage on the end of the Intan cable. Put an electrode array on the end of the amplifier, put that in saline in a shielded location. NOTE: Only the tips of the electrodes can go in the saline- if it gets submerged to the epoxy you will start seeing shorts.
Open RHD2000 Interface. Load settings 'D:/acute ephys/2018 Acute Settings'. Type the subject's name in the 'file name' box, this will prepend it to each recording filename.
Click 'Run'. You should see a bunch of noise because if you're reading these instructions the rig probably hasn't been de-noised in a while. Spend somewhere between 15 minutes and 3 days de-noising the rig. Noise should be under 50 uV with no noticeable cycling. 
Run an impedance measurement to check on the health of your electrode array.
Set up a directory for your files. We typically use: D:acute ephys/subject_name/ and then you should have three folders: pyoperant, stimuli, and RHD. You will need to populate the stimuli folder, for audio playback pyoperant will need the pyoperant folder to exist, and RHD files should be saved to the RHD folder.

To play auditory stimuli:
The Intan chip has to be running- iet RDH2000 Interface must be actively running ('Run' has to be clicked). 
Edit "C:/Code/pyoperant/pyoperant/tlab/acute_playback.yaml" and verify subject name and save folder are correct.

Start Ipython (use 'Anaconda Prompt').
``` 
from pyoperant.tlab import chronic_playback
from pyoperant import configure
config = configure.ConfigureYAML.load("C:/Code/pyoperant/pyoperant/tlab/acute_playback.yaml")
e = chronic_playback.ChronicPlayback(**config)
e.run()


Once you have sound playing, verify you see signal on all channels of the Intan recorder, including the two mic channels ('Board ADC Inputs') and the digital timestamps are being recorded ('Board Digital Inputs'). 

You are ready to record. 





Troubleshooting:
Error:
DAQmxStopTask(AnalogOutputTask(u'_unnamedTask<0>'),) warning:
  Finite acquisition or generation has been stopped before the requested number
of samples were acquired or generated.
Solution: Make sure Intan RHD2000 Interface software is actively running (it doesn't have to be recording, but it has to be at least running (waveform changing) for the clock to be ticking for the audio to work.