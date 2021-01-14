# Troubleshooting the Pecking Test

The common issues we see are:

1. Can't run `pecking_test run BOX_NUM` or another command you need

2. Pecking test crashing on program start (`OSError: [Errno 17] File exists`, `pyoperant.errors.InterfaceError`)

3. Pecking test crashing spontaneously

4. No sound coming from speakers

5. Trials starting without bird pecking

6. Double pecks (one peck triggering two trials in quick succession)

7. Preference test microphones out of battery

8. Computer out of space. restart webcams and run `truncate -s 0 /home/fet/.cache/upstart/unity7.log`

Many of the problems can be solved-ish by verifying that [`/etc/asound.conf` has the right contents](Pecking-Test-Documentation#alsa) and then [restarting the various audio softwares we are running]().

8. [Commands for restarting things](Troubleshooting-the-Pecking-Test#8-commands-for-restartingreloading-audio-software)

9. If boxes have crashed there may be ghost processes running. You will want to kill them.

---

## 1 Can't run `pecking_test run` or another command you need

If you run into a documented command that is not working, first check for typos in the command (and in the instructions!). Other than that, if a command can't be run its possible the $PATH environment variable is not set correctly.

Check that when you run `echo $PATH` that it [is correct](Pecking-Test-Documentation#path-and-pythonpath).

## 2 Pecking test crashing on program start

#### OSError: [Errno 17] File exists
Error:
> ```
> File "/home/fet/scripts/pecking_test", line 176, in <module>
>   args.func(args)
> File "/home/fet/scripts/pecking_test", line 15, in run
>   run_pecking_test(args)
> File "/home/fet/python_path/pyoperant/tlab/pecking_test.py", line 330, in run_pecking_test
>   os.symlink(parameters["experiment_path"], data_link)
> OSError: [Errno 17] File exists
> ```

The pecking test tries to make a helpful link from `~/data_box5` (or whichever box) to a specific folder for the subject/day. Its supposed to get cleared out each time but sometimes it remains for some reason. To clear it out:

```shell
cd /home/fet
ls -l
```

You should see some lines that look like this:

```shell
lrwxrwxrwx 1 fet fet     33 Oct 1 11:01 data_Box2 -> /home/fet/data/GrePin7606M/011020
lrwxrwxrwx 1 fet fet     33 Oct 1 11:03 data_Box3 -> /home/fet/data/BluYel0239F/011020
```

Here `data_Box2` and `data_Box3` are the symlinks (they may be `data_Box5` and `data_Box6` if you are on chubbyninja. Remove them with

```shell
rm data_Box2 data_Box3
```

### pyoperant.errors.InterfaceError

The code may fail to start with an error that looks something like this (though the specific audio device may be different).

> ```
> File "/home/fet/python_path/pyoperant/interfaces/pyaudio_.py", line 119, in open
>     raise InterfaceError('could not find pyaudio device %s' % (self.device_name))
> pyoperant.errors.InterfaceError: could not find pyaudio device ROCCAT Juke: USB Audio (hw:1,0)
> ```

Check the `local_tlab.py` file to make sure that the audio devices are correct. Try [restarting everything](Troubleshooting-the-Pecking-Test#8-commands-for-restartingreloading-audio-software), especially unplugging and replugging all usb devices.

## 3 Pecking test crashing spontaneously

Pecking test crashing is often due to problems with the sound hardware and software.

In depth debugging will require you to [understand the audio device configuration on chubbyninja and pumpkin](Pecking-Test-Documentation#2-audio-software-and-hardware). But these are the first things to try:

1. Check that the alsa config file `/etc/asound.conf` matches [this `asound.conf`](Pecking-Test-Documentation#alsa). If it doesn't, fix it and go to step 2. Most likely candidates for being wrong are the lines `pcm: "hw:Analog"` and `channels 2`.

2. [Restart alsa](Troubleshooting-the-Pecking-Test#8-commands-for-restartingreloading-audio-software)

3. [Restart pulseaudio](Troubleshooting-the-Pecking-Test#8-commands-for-restartingreloading-audio-software)

4. [Restart udev](Troubleshooting-the-Pecking-Test#8-commands-for-restartingreloading-audio-software) (the lowest level of the bunch - this is the linux device manager that sees connected devices (e.g. soundcard) and maps it to a name "Analog" as seen in the alsa conf)

5. Unplug all usb devices and plug them back in. Retry previous steps and/or reboot the entire computer.

## 4 No sound coming from speakers

This can be caused by many things. Here are things to try that might lead you to a solution.

1. Verify the problem with `pecking-test test-audio -b BOX_NUMBER`. If it raises an error like `pyoperant.errors.InterfaceError: could not find pyaudio device speaker1`, first check that the audio interface is plugged in with USB and is seen in the list of audio devices with `aplay -l` (shows up as `U192k [UMC404HD 192k], device 0: USB Audio [USB Audio]`). If it isn't, try unplugging and replugging the audio interface. If that doesn't work, jump to step 5 and 6 (restarting things and checking configuration).

2. Open "System settings > Sound" and change the output device to "Analog Output-UMC404HD 192k". Click "Test" and test front left, front right, rear left, and rear right audio. Sound should come out of each of the operant boxes (front left > box2, front right > box3, rear left > box5, rear right > box6. Can also try opening a browser window and play a video on YouTube, while changing the system output device.

3. Try playing sound out of each speaker independently from the command line with `aplay - D speaker0 ~/test_song.wav` (or speaker1). This should probably fail if step 2 failed.

5. If you did steps 2 and 3, and there was no sound but the commands didn't error, the audio interface is probably working. Check that the cables are all connected and the amplifiers are turned up. The audio output cables on the audio interface (red and white RCA cables) should connect to two amplifiers. The amplifier dials should be turned up to the "Song" labels; this is quite sensitive so if they are just slightly turned down there might be no sound output.

6. First try unplugging and replugging the physical sound card. If that doesn't work, programs to investigate and reboot or reinstall (see previous section): alsa, pulseaudio, udev.

7. Check `/etc/asound.conf`, it should be referencing the address of the Roccat soundcard, which is usually either hw:2,0 or hw:1,0. Sometimes asound.conf seems to change automatically, which we don't understand. But when the computer reboots the address gets assigned automatically and you have to manually change asound.conf to match.
First type `cat /proc/asound/cards` to find the address of the Roccat soundcard. `lsusb` may be helpful too.
Then change `asound.conf` to match. 
You will also need to change local_tlab.py: `mic="ROCCAT Juke: USB Audio (hw:1,0)" to match as well, under the appropriate boxes. (~ lines 250 and 260)

8. Check all devices that can work as sound cards with `cat /proc/asound/cards`. To check the usb devices type `lsusb`

## 5 Trials starting without bird pecking

If trials are triggering themselves over and over without the bird pecking for them, the key is probably stuck. It is possible seeds may have gotten into the button's mechanism. You may need to unscrew the casing around the button to clean it out.

## 6 Double pecks (one peck triggering two trials in quick succession)

You may observe that sometimes one peck may trigger multiple trials in quick succession. Sometimes birds naturally will peck twice in quick succession but if you look closely you might see that the bird is only pecking once. This might mean the button is overly sensitive.

While physically tightening the button (screwing it in more) might help, it is hard to tune without making the button too hard to press. Right now we currently just let it be and remove double pecks (with a threshold of about 200ms) - if a second peck comes in faster than this interval, we reject the preceding trial (code in [pecking_analysis repo](https://github.com/theunissenlab/pecking_analysis/tree/master/pecking_analysis)).

## 7 Preference test microphones out of battery

Pick up new batteries at the [Barker storeroom]().

## 8 Commands for restarting/reloading audio software

#### Reload alsa
```
sudo /etc/init.d/alsa-utils stop
sudo alsa force-reload
sudo /etc/init.d/alsa-utils start
```

#### Restart pulseaudio
```
systemctl --user restart pulseaudio.service
```

#### Reload udev
```
udevadm control --reload-rules
udevadm trigger
```

#### Unplug and replug soundcard

Just physically unplug and replug the external soundcard from the usb port.

## 9. Kill ghost processes. 

If you force quit the program you need to check if the process is still running in the background. To do this search for processes with the keyword 'pecking' by using the command `ps -ef | grep pecking`. Ignore processes that are jupyter notebooks, but if you find ghost processes you kill them with the command `kill`.
