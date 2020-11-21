**[Jump straight to Troubleshooting](Troubleshooting-the-Pecking-Test)** if something's broken and you are trying to fix it. Detailed notes of the setup and configuration of the pecking test in NAF 125 is [here](Pecking-Test-Documentation).

# These instructions are for preparing for a new pecking test experiment. For day to day operation of a pecking test, go to [Running the Pecking Tests](https://github.com/theunissenlab/lab-documentation/wiki/Running-the-Pecking-Test/_edit)

## 1 Preparing for an experiment

We use operant conditioning boxes designed by which are housed in NAF 125. They are controlled by two linux boxes and interface with the boxes via arduinos.

<details>
<summary>1. Preparing boxes </summary>

<br>

* Make sure the operant boxes are clean, have water, and the lights and fans work. 
</details>

<details>
<summary>2. Testing boxes </summary>

<br>

* TODO: link to the section at the end? 

</details>
<br>

<details>
<summary>3. Preparing stimulus files</summary>

<br>

Do the following on your workstation (not ideal to do this in 125).

1. Acquire MATLAB code in [this github project](https://github.com/theunissenlab/operant/tree/master/pecking). The file is `Stim_CreaterFET.m`.  We'll update this to python... someday. (TODO: also, run apply_filt first?)

2. Record and cut the audio into one call per wav file (make sure the wav file is 1 channel)

3. Create two folders, one called `XXXX_raw` and one called `XXXX_out` (You can replace XXXX with whatever)

4. In the `XXXX_raw` folder, add the wav files recorded, name them `[BIRDNAME]_DC_0.wav`

5. In line 46, change the filename template to use DC or SO or whatever prefix you want.

6. Edit the input directory to point to the `XXXX_raw` folder and the output directory to `XXXX_out`

7. Edit how long you want the stim files to be and how many renditions to scatter throughout each one.

8. Run.

9. Upload the files you made in `XXXX_out` to a new stimulus directory on [pumpkin's google drive stimulus folder](https://drive.google.com/drive/folders/0B311I0GI0RNPMTJqWnF3UERwTTg) and [chubbyninja's folder too](https://drive.google.com/drive/folders/1Vbm3pNsAW-bmMh6ecRP2D4fihrazWMBK). Make sure your new directory has a unique name! These will be synced automagically to those computers.

</details>
<br>

<details>
<summary>4. Setting up config yaml</summary>

<br>

* Edit the file `/home/fet/code/pyoperant/pyoperant/tlab/pecking_test.yaml`
* Edit the file `/home/fet/drive/Pecking_test/PychonConfig/experment_pumpkin/configs/Box2.yaml` 
* Or the file `/...experiment_chubbyninja/...` Box3... as appropriate

</details>
<br>

<details>
<summary>5. (Optional) Prepare for preference tests</summary>

<br>

* If you want to run preference tests, make sure you have create a stimulus directory with the files created already. They should be located in the same stimulus directory as the rewarded and nonrewarded stim files (e.g. `d`)

* Microphones should be plugged in and placed in the operant boxes

* Edit the file `/home/fet/code/pyoperant/pyoperant/tlab/local_tlab.py` so that the line for the soundcard is in the initialization of the correct box. You'll probably be switching this each day.

</details>
<br>

<details>
<summary>6. Set up webcams</summary>

<br>

Do this for each box:
* Open a terminal on the corresponding computer

* Type `guvcview` to spawn a webcam process

* Select the webcam input for the correct box

* If you don't get the right webcam, try it again.

</details>
<br>

<details>
<summary>6. Fasting the subjects</summary>

* On the day before the first session, you need to fast the subjects [see AUP for how long in advance this should be done]().

* Acquire a yellow OLAC cage card for each cage that will need to be fasted.

* Remove the feeder(s) from the cage(s). Dump out any excess seed in the bottom tray of the cage(s).

* Initial and date the back of the yellow card, and place it on the cage to notify OLAC that the cage should not receive food.

</details>
<br>



## 2 Shaping (initial training of birds on the task)

The shaping procedure originall developed by Julie works quite nicely and takes about 1-2 weeks. Nearly every subject will successfully learn the task (though we've seen that males seem to be slower to explore at the beginning). The [original documentation is on Google Drive](https://docs.google.com/document/d/1Y8LoRRMVmlmyogwoNkdUpcGMJc_ZwLDHiJvbEAQT7zE/edit).

1. Make sure some seeds are taped on the button
2. Place a pinch of seeds around feeder opening
3. Start `ipython` on each chamber terminal and initialize the communication with the box. (Note that when writing code, # acts as a comment sign which means that whatever follows it is not read by the program).
```python
In [0]: from pyoperant.tlab.local_tlab import Box5  #Change Box5 to Box2 or any other box, as needed
In [1]: b = Box5() # Same here
```
4. Bring the pecking test cage into room 125.  Turn off the room lights and weigh the bird.  Bird should not lose more than 10% of their beginning weight!  (from first day of fasting)
5. Place the bird in operant chamber (don’t forget to weigh them before)
6. Put the feeder up using python command
```python
In [3]: b.feeder.up()
```
7. Let bird acclimate and explore, monitoring their visits to the feeder
8. As soon as the bird start to eat, set up the timer so the feeder would go down after 30s
```python
In [4]: b.feeder.feed(30)
```
9. Feed the bird that way 3 to 5 times waiting 1-2 min minimum between each feed
10. Once the bird got that association, quit python (`quit()`) and run a regular shaping test with the reward stimulus set at 100% ([edit the yaml file](Pecking-Test-Documentation#yaml-file)). We now want the bird to come and peck on the bright key and hear the sound each time it pecks and get access to the feeder.
11. Once the bird fed by itself 5-10 times then, introduce the non rewarded stimulus by [changing the weight on the yaml file](Pecking-Test-Documentation#yaml-file) to 20% of unrewarded stim (80% rewarded).
12. Once the bird fed itself for 5-10 times increase the percentage of unrewarded stim to 50% (50% rewarded)
13. Once it fed for 5 times, increase the percentage of unrewarded stim to 80% (20% rewarded).
14. At this point we want a test where the subject is significantly interrupting nonrewarded stimuli compare to the reward. Use `pecking_test data` or check the Jupyter notebook to find out. When that test is significant, we can move forward!
