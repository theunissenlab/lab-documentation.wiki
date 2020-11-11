# Day to day operation of the pecking test

**[Jump straight to Troubleshooting](Troubleshooting-the-Pecking-Test)** if something's broken and you are trying to fix it. Detailed notes of the setup and configuration of the pecking test in NAF 125 is [here](Pecking-Test-Documentation).

These are instructions for running an experiment using the operant boxes for sound discrimination in zebra finches, as see in previous work from the lab such as [this one by Julie](https://www.ncbi.nlm.nih.gov/pubmed/30279497). The [original version of this page is on our Google Drive.](https://docs.google.com/document/d/1Y8LoRRMVmlmyogwoNkdUpcGMJc_ZwLDHiJvbEAQT7zE/edit)

[Preparing the pecking test](https://github.com/theunissenlab/lab-documentation/wiki/Preparing-the-Pecking-Test)has more information about how to set up the hardware and software at the beginning of an experiment.

## Table of Contents

1. Preparing for an experiment (before bringing the birds in)

2. Run the Test

3. End the Test

4. Shaping (initial training of birds on the task)

5. Preference Test Instructions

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

## 2 Run the Test

<br>

1. Double-check the configuration files, the boxes have a water container, and the feeders have sufficient seed level, and the webcams are working (https://github.com/theunissenlab/lab-documentation/wiki/Preparing-the-Pecking-Test/).

2. (Optional) Double-check the preference test microphones are in the proper boxes, local_tlab.py is [correctly configured]((https://github.com/theunissenlab/lab-documentation/wiki/Preparing-the-Pecking-Test/)), and the microphones are on. 

3. Weigh the birds and seed w/ feeder, note all info in the notebook
  - Bring the birds in from the colony room on a cart.
  - Tare the scale with the nest box on it, with the lid on and tape across the front opening.
  - To help catch the birds, turn the lights off in room 125, which settles the birds. It may be necessary to turn the monitors off as well to get the room dark enough for them to stop trying to fly.
  - Weight the bird in the nest box, then put it in the appropriate cage.
  - Immediately after putting each bird in his or her box run the program (step 4). Ideally birds will never be in the boxes without the program running. But you also don't want the program running without a bird in the box, especially if you're doing preference tests.
  - Birds should not lose more than 10% of their initial weight and should never go below 10g. *Reach out immediately if a bird is in the range 10-11g*.

4. For each box, run `pecking_test run BOXNUM`
  - To mitigate the consequences of [the program crashing](Troubleshooting-the-Pecking-Test#3-pecking-test-crashing-spontaneously), run it with `keepalive "pecking_test run BOXNUM"` instead to spawn a program that will continuously restart the test if it crashes. **As of 11/20 this hasn't been working.**
  - If preference testing is configured, run it with `keepalive "pecking_test run BOXNUM --preference"`. This will spontaneously play back the vocalizations saved in the preference test wav folder (defined in the yaml) with no reward contingency. See Preference Test Instructions at the end of this document as well.


5. Monitor subjects on the webcams and Jupyter notebook. 
 -  Watch each subject long enough to verify the box is still working. 
 -  Ideally someone will continuously watch the birds all day (either via webcam or in person), but they should at least be checked on every couple hours to make sure the box hasn't crashed.

## 3 Ending the test

1. Stop the `pecking_test` code for all 4 boxes with Ctrl+C. If you used the keepalive command you may have to force quit the program, which you can do by closing the terminal window. IMPORTANT: If you force quit the program you need to check if the process is still running in the background. To do this search for processes with the keyword 'pecking' by using the command TODO WHAT IS THE COMMAND. Ignore processes that are jupyter notebooks, but if you find ghost processes you kill them with the command TODO DETAIL THIS MUCH BETTER.

2. Make sure the scale is ready and zeroed, with a nest box with the main entrance taped over.

3. One by one, remove the birds from their operant boxes, weigh them, and put them into their home cage(s). Note their weights and the change in weight in the notebook. I find that it helps to turn off the lights before this step so they are not as likely to fly around if they escape your clutches.

4. For each box, weigh the uneaten seed. Sweep up seed that has fallen out around the feeder and weigh it along with the feeder, and note the total and daily change.

5. (If the birds will be run tomorrow) If the birds did not eat enough or are losing too much weight, weigh out the amount of seed you need to supplement them. [See our current AUP for guidelines]() - they should eat about 2g of seed per day. This is only typically necessary during shaping since when they get good at this task they usually eat enough to stay at a healthy weight.

6. (If the birds will be run tomorrow) **Sign the yellow cage card** with your initials and today's date. This is required to notify OLAC that the birds are supposed to be fasted. Make sure the cage card is prominently displayed on the cage.

7. (If the birds will not be run tomorrow) Place a feeder in each subject's cage.

6. Return the subjects to the colony room.

5. (If you ran preference tests) Remember to turn off the preference test microphones to save battery.

6. (If end of week) Clean the pecking test boxes and sign the cleaning log by the door of 125. 

## 4 Shaping (initial training of birds on the task)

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

## 5 Preference Tests

We typically run preference tests at the same time as the operant conditioning pecking tests. This means we play distance calls periodically into the box and record audio for a few seconds afterwards (TODO exactly how many seconds?). Only one box from each computer can run a preference test at a time (either Box 2 OR Box 3, and either Box 5 OR Box 6), and thus we typically switch from box to box each day.

For detailed instructions on how to initially set up the preference test and stimuli up, go to: [Preparing the pecking test](https://github.com/theunissenlab/lab-documentation/wiki/Preparing-the-Pecking-Test)

On a daily basis, you need to do three things:

1. Put the microphone in the appropriate box and turn it on in the morning and off at night.

2. Tell pyoperant which box has a microphone. You do this by commenting out or in the appropriate line of code in /home/fet/code/pyoperant/pyoperant/tlab/local_tlab.py.
For instance, to switch the mic between Box 5 and Box 6 you would access local_tlab.py (usually usuing Atom) on ChubbyNinja (computer monitor on left, which controls box 5 and 6). The line with the ROCCAT mic should either be commented out in Box5 (add a '#') or Box6. The configuration below would be to run the preference test on Box 6:
 
class Box5(Panel125):

    def __init__(self, *args, **kwargs):
        super(Box5, self).__init__(name="Box 5",
                                   arduino="/dev/ttyArduino_box5",
                                   speaker="speaker0",
                                #    mic="ROCCAT Juke: USB Audio (hw:2,0)",
                                   *args, **kwargs)


class Box6(Panel125):

    def __init__(self, *args, **kwargs):
        super(Box6, self).__init__(name="Box 6",
                                   arduino="/dev/ttyArduino_box6",
                                   speaker="speaker1",
                                   mic="ROCCAT Juke: USB Audio (hw:2,0)",
                                   *args, **kwargs)

3. Add '--preference' to the end of the command to invoke the pecking test.

Audio files get saved into the data folder (for instance: /home/fet/data/GreWhi2703M/031120/audio_recordings/GreWhi2703M_trialdata_20201103095214/trial1.wav) and you can look at them to make sure the mic is working. 