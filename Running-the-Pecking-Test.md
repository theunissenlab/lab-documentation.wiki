# Day to day operation of the pecking test

**[Jump straight to Troubleshooting](Troubleshooting-the-Pecking-Test)** if something's broken and you are trying to fix it. Detailed notes of the setup and configuration of the pecking test in NAF 125 is [here](Pecking-Test-Documentation).

These are instructions for running an experiment using the operant boxes for sound discrimination in zebra finches, as see in previous work from the lab such as [this one by Julie](https://www.ncbi.nlm.nih.gov/pubmed/30279497). The [original version of this page is on our Google Drive.](https://docs.google.com/document/d/1Y8LoRRMVmlmyogwoNkdUpcGMJc_ZwLDHiJvbEAQT7zE/edit)

## Table of Contents

1. Preparing for an experiment (daily chores)

2. Day to day operation

3. Shaping (initial training of birds on the task)

---

## 1 Preparing for an experiment

We use operant conditioning boxes designed by which are housed in NAF 125. They are controlled by two linux boxes and interface with the boxes via arduinos.

<details>
<summary>1. Preparing boxes </summary>

<br>

* Make sure the operant boxes are clean. 
* Make sure each box has a clean water.
* Weigh the food hopper for each box and record the value (on both the lab notebook and the google sheet). TODO: link google sheet
* Test that each box is working. 

</details>

<details>
<summary>2. Testing boxes </summary>

<br>

* For each box, go to the yaml file (Box2.yaml) and change the subject name to 'test'. 
* Type 'pecking_test run 2' (for box 2), or 'pecking_test run 2 --preference', as appropriate.
* Verify you can hear the audio, the button works, and the hopper goes up and down.
* Change the yaml files back to the appropriate subject names. 

</details>
<br>

<details>
<summary>3. Run the Test</summary>

<br>

1. Double-check the configuration files, the boxes have a water container, and the feeders have sufficient seed level

2. Ensure that the webcams are on. If not, repeat the "Set up webcams" set from the [preparation](https://github.com/theunissenlab/lab-documentation/wiki/Preparing-the-Pecking-Test/).

3. (Optional) Double-check the preference test microphones are in the proper boxes, local_tlab.py is [correctly configured]((https://github.com/theunissenlab/lab-documentation/wiki/Preparing-the-Pecking-Test/)), and the microphones are on. 

4. Weigh the birds and seed w/ feeder, note all info in the notebook
  - Birds should not lose more than 10% of their initial weight and should never go below 10g. *Reach out immediately if a bird is in the range 10-11g*.

5. For each box, run `pecking_test run BOXNUM`
  - To mitigate the consequences of [the program crashing](Troubleshooting-the-Pecking-Test#3-pecking-test-crashing-spontaneously), run it with `keepalive "pecking_test run BOXNUM"` instead to spawn a program that will continuously restart the test if it crashes.
  - If preference testing is configured, run it with `keepalive "pecking_test run BOXNUM --preference"`. This will spontaneously play back the vocalizations saved in the preference test wav folder (defined in the yaml) with no reward contingency.


6. Monitor subjects on the webcams and Jupyter notebook

### Ending the test

1. Stop the `pecking_test` code for all 4 boxes with Ctrl+C

2. Make sure the scale is ready and zeroed, with a nest box with the main entrance taped over.

3. One by one, remove the birds from their operant boxes, weigh them, and put them into their home cage(s). Note their weights and the change in weight in the notebook. I find that it helps to turn off the lights before this step so they are not as likely to fly around if they escape your clutches.

4. For each box, weigh the uneaten seed. Sweep up seed that has fallen out around the feeder and weigh it along with the feeder, and note the total and daily change.

5. (If the birds will be run tomorrow) If the birds did not eat enough or are losing too much weight, weigh out the amount of seed you need to supplement them. [See our current AUP for guidelines]() - they should eat about 2g of seed per day. This is only typically necessary during shaping since when they get good at this task they usually eat enough to stay at a healthy weight.

6. (If the birds will be run tomorrow) **Sign the yellow cage card** with your initials and today's date. This is required to notify OLAC that the birds are supposed to be fasted.

7. (If the birds will not be run tomorrow) Place a feeder in each subject's cage.

6. Return the subjects to the colony room

5. (If you ran preference tests) Remember to turn off the preference test microphones to save battery

6. (If end of week) Clean the pecking test boxes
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
<summary>3. Setting up config yaml</summary>

<br>

* Edit the file `/home/fet/code/pyoperant/pyoperant/tlab/pecking_test.yaml`

</details>
<br>

<details>
<summary>4. (Optional) Prepare for preference tests</summary>

<br>

* If you want to run preference tests, make sure you have create a stimulus directory with the files created already. They should be located in the same stimulus directory as the rewarded and nonrewarded stim files (e.g. `d`)

* Microphones should be plugged in and placed in the operant boxes

* Edit the file `/home/fet/code/pyoperant/pyoperant/tlab/local_tlab.py` so that the line for the soundcard is in the initialization of the correct box. You'll probably be switching this each day.

</details>
<br>

<details>
<summary>5. Set up webcams</summary>

<br>

Do this for each box:
* Open a terminal on the corresponding computer

* Type `guvcview` to spawn a webcam process

* Select the webcam input for the correct box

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

## 2 Day to day operation

### Starting the test

1. Checking the configuration files, the boxes have a water container, and the feeders have sufficient seed level

2. Ensure that the webcams are on. If not, repeat the "Set up webcams" set from the preparation.

3. (Optional) Prepare preference test microphones and configuration

4. Weigh the birds and seed w/ feeder, note all info in the notebook
  - Birds should not lose more than 10% of their initial weight and should never go below 10g. *Reach out immediately if a bird is in the range 10-11g*.

5. For each box, run `pecking_test run BOXNUM`
  - To mitigate the consequences of [the program crashing](Troubleshooting-the-Pecking-Test#3-pecking-test-crashing-spontaneously), run it with `keepalive "pecking_test run BOXNUM"` instead to spawn a program that will continuously restart the test if it crashes.
  - If preference testing is configured, run it with `keepalive "pecking_test run BOXNUM --preference"`. This will spontaneously play back the vocalizations saved in the preference test wav folder (defined in the yaml) with no reward contingency.


6. Monitor subjects on the webcams and Jupyter notebook

### Ending the test

1. Stop the `pecking_test` code for all 4 boxes with Ctrl+C

2. Make sure the scale is ready and zeroed, with a nest box with the main entrance taped over.

3. One by one, remove the birds from their operant boxes, weigh them, and put them into their home cage(s). Note their weights and the change in weight in the notebook. I find that it helps to turn off the lights before this step so they are not as likely to fly around if they escape your clutches.

4. For each box, weigh the uneaten seed. Sweep up seed that has fallen out around the feeder and weigh it along with the feeder, and note the total and daily change.

5. (If the birds will be run tomorrow) If the birds did not eat enough or are losing too much weight, weigh out the amount of seed you need to supplement them. [See our current AUP for guidelines]() - they should eat about 2g of seed per day. This is only typically necessary during shaping since when they get good at this task they usually eat enough to stay at a healthy weight.

6. (If the birds will be run tomorrow) **Sign the yellow cage card** with your initials and today's date. This is required to notify OLAC that the birds are supposed to be fasted.

7. (If the birds will not be run tomorrow) Place a feeder in each subject's cage.

6. Return the subjects to the colony room

5. (If you ran preference tests) Remember to turn off the preference test microphones to save battery

6. (If end of week) Clean the pecking test boxes

## 3 Shaping (initial training of birds on the task)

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
