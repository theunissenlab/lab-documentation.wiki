# Issuse when operating pecking test boxes

## Pecking test crashing

We commonly see this error, which crashes the pecking test and must be manually restarted:

```
"2019-02-15 14:53:16,247","INFO","Finishing session 1 at Fri Feb 15 14:53:16 2019"
"2019-02-15 14:53:16,247","INFO","Finished all sessions."
"2019-02-15 14:53:16,554","INFO","Exiting Session state"
"2019-02-15 14:53:16,555","CRITICAL","IOError('close() called during concurrent operation on the same file object.',)"
"2019-02-15 14:53:16,555","INFO","Exiting Idle state"
"2019-02-15 14:53:16,555","CRITICAL","IOError('close() called during concurrent operation on the same file object.',)"
"2019-02-15 14:53:16,564","ERROR","Unhandled exception: Traceback (most recent call last):
 File "/home/fet/bin/pecking_test", line 171, in <module>
   args.func(args)
 File "/home/fet/bin/pecking_test", line 15, in run
   run_pecking_test(args)
```

We have yet to figure this out, but for now we just should take note that it happened and restart the pecking test.

## Audio output issues

Audio is played from chubbyninja and pumpkin through USB soundcards, through an amplifier, and out of speakers in Boxes 2, 3, 5 and 6.

### Test pecking test audio

```(bash)
$ pecking_test test_audio <box-number>
```

If the above command raises an error that looks like

```pyoperant.errors.InterfaceError: could not find pyaudio device speaker1```

then something with alsa (ubuntu sound manager) might be messed up. You can reload the alsa configuration with the following commands

```
$ sudo /etc/init.d/alsa-utils stop
$ sudo alsa force-reload
$ sudo /etc/init.d/alsa-utils start 
```

## Missed pecks and double pecks

Right now double pecks should be removed during data analysis by identifying peck events that occur too closely in time (less than 200ms might be a good threshold).