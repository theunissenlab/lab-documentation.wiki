The matlab code for preparing stimuli is located [in the operant repository under pecking](https://github.com/theunissenlab/operant/tree/master/pecking), the file is Stim_CreatorFET.m

0. Record and cut the audio into one call per wav file (make sure the wav file is 1 channel)

1. Create two folders, one called XXXX_raw and one called XXXX

2. In the XXXX_raw folder, add the wav files recorded, name them [BIRDNAME]_xxx_0.wav

3. In line 46, change the filename template to use DC or SO or whatever prefix you want

4. Run.