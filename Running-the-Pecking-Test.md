# Day to day operation of the pecking test

**[Jump straight to Troubleshooting](Troubleshooting-the-Pecking-Test)** if something's broken and you are trying to fix it. Detailed notes of the setup and configuration of the pecking test in NAF 125 is [here](Pecking-Test-Documentation).

These are instructions for running an experiment using the operant boxes for sound discrimination in zebra finches, as see in previous work from the lab such as [this one by Julie](https://www.ncbi.nlm.nih.gov/pubmed/30279497). The [original version of this page is on our Google Drive.](https://docs.google.com/document/d/1Y8LoRRMVmlmyogwoNkdUpcGMJc_ZwLDHiJvbEAQT7zE/edit)

[Preparing the pecking test](https://github.com/theunissenlab/lab-documentation/wiki/Preparing-the-Pecking-Test)has more information about how to set up the hardware and software at the beginning of an experiment.

## Table of Contents

1. Daily checks

2. Running the Test

3. Ending the Test

---

## 1 Daily checks

1. Double-check that the subject names and stimulus directories are correct in the configuration files (`pecking-test edit-config`), the boxes have a water container, and the feeders have sufficient seed level.

2. Run the diagnostic tests (`pecking-test diagnostics`) to make sure they are all working. This involves checking that sound is being emitted, and that the microphones are on, in their correct boxes, and connected to the audio interface,

3. Weigh the birds and seed w/ feeder, note all info in the notebook
    * Bring the birds in from the colony room on a cart.
    * **Tare the scale with the nest box on it**, with the lid on and tape across the front opening.
    - To help catch the birds, turn the lights off in room 125, which settles the birds. It may be necessary to turn the monitors off as well to get the room dark enough for them to stop trying to fly.
    - **Weigh the bird in the nest box**, then put it in the appropriate box number.
    - Immediately after putting each bird in his or her box **run the program for that box** (see following steps). Ideally birds will never be in the boxes without the program running. But you also don't want the program running without a bird in the box, especially if you're doing preference tests.
    - Birds **should not lose more than 10% of their initial weight and should never go below 10g**. *Reach out immediately if a bird is in the range 10-11g*.

## 2 Running the test

1. For each box, run `pecking-test run -b BOXNUM --preference` (Method 1). Omit the `--preference` if not running preference tests.

    > (Alternate method) A new command I'm working on for running the tasks in the background is **peckd**. `peckd start BOXNUM` runs the pecking tests in the background. The status of the screen sessions can be monitored with `peckd status`, and the log output of all boxes simultaneously can be viewed with `peckd log all` - this will show the error logs if something goes wrong. Add a `--preference` option to run with preference tests.

2. Monitor subjects on the webcams and Jupyter notebook. 
   -  Watch each subject long enough to verify the box is working.
   -  Ideally someone will continuously watch the birds all day (either via webcam or in person), but they should at least be checked on every couple hours to make sure the box hasn't crashed
   -  The notebook can be loaded at `http://localhost:8888` on the Optiplex computer. If its not loading, use `systemctl stop|start|restart` notebook to reset the notebook server. More info (link TODO)

## 3 Ending the test

1. Check the status of the tests

```shell
peckd status
```

2. Prepare the scale with a nest box (hole taped closed) and zero it.

3. For each subject:

    a. Stop the test with the following command (replace `BOX` with the box number)
    ```
    peckd stop BOX
    ```

    b. Remove the bird from the operant box, weigh it, and put it into its home cage. Note the weight and change in weight in the lab notebook.

4. For each box


1. Stop the boxes with Ctrl-C (if using the `pecking-test` command)

    > If using the alternate `peckd` method, use `peckd stop 2|3|5|6` (one at a time) to stop each box and `peckd status` to check that they are stopped.

2. Make sure the scale is ready and zeroed, with a nest box with the main entrance taped over.

3. One by one, remove the birds from their operant boxes, weigh them, and put them into their home cage(s). Note their weights and the change in weight in the notebook. I find that it helps to turn off the lights before this step so they are not as likely to fly around if they escape your clutches.

4. For each box, weigh the uneaten seed. Sweep up seed that has fallen out around the feeder and weigh it along with the feeder, and note the total and daily change.

    5. (If the birds will be run tomorrow) If the birds did not eat enough or are losing too much weight, weigh out the amount of seed you need to supplement them. [See our current AUP for guidelines]() - they should eat about 2g of seed per day. This is only typically necessary during shaping since when they get good at this task they usually eat enough to stay at a healthy weight.

    6. (If the birds will be run tomorrow) **Sign the yellow cage card** with your initials and today's date. This is required to notify OLAC that the birds are supposed to be fasted. Make sure the cage card is prominently displayed on the cage.

    7. (If the birds will not be run tomorrow) Place a feeder in each subject's cage.

6. Return the subjects to the colony room.

    5. (If you ran preference tests) Remember to turn off the preference test microphones to save battery. Does not apply if using phantom powered mics (new as of Jan 2021).

    6. (If end of week) Clean the pecking test boxes and sign the cleaning log by the door of 125. 