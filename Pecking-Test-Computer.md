We are transitioning to running all pecking test boxes in 125 on one computer. Most things will be similar to the old setup. We will be using the Behringer UMC404HD audio interface for audio in/out.

## TODOs

Getting everything running

1. Set up insync data syncing with Google Drive
2. Acquire audio adapters for UMC404HD playback outputs (1/4" or RCA -> banana plugs?)
3. Test that the pecking test data notebook works
4. Configure audio input via UMC404HD (both alsa config and python?)

Improvements

1. Set PATH and PYTHONPATH correctly (and set PYTHONPATH per code base)
2. Mount remote drive zdrive (under whose/which credentials?)
3. Desktop shortcuts to launch webcams
4. Get a new USB pci card that is compatible with Ubuntu 20.04 (linux kernel 5.4)
5. Timestamp and Trial info overlay on webcam feeds
6. Periodic uploads to zdrive

## OS

* hostname: plump
* user: fet
* pw: finchfinchfin

Upgraded from Ubuntu 18.04 to 20.04

## Installed software

* python3.9 `sudo apt install python3.9-dev`

* git `sudo apt install git`

* portaudio `sudo apt install portaudio19-dev` (needed for pecking test pyaudio)

* nodejs and npm `sudo apt install nodejs npm` (needed only for jupyterlab extensions)

* vlc (installed from .deb file)

* slack

* nettools `sudo apt install nettools`

## Setting up webcams

When devices udev gives them a file descriptor in /dev. For webcam devices, they are mapped to /dev/video0, /dev/video1, etc. The order is not consistent, so we want to recognize which webcam corresponds to which box and assign it to a static path /dev/video_box2, etc.

To do this, you can interrogate the device attributes with `udevadm /dev/video{idx}`. For the webcams, we can see that each device has a serial number. You can figure out which serial number then corresponds to each box, and add a udev rule that identifies the device by serial number (`ATTRS{serial}==`), and then assigns that device to a symlink (`SYMLINK+=video_box{box}`).

TODO: vlc stuff, streaming stuff

## Setting up audio interface

The UMC404HD interface has 4 playback outputs. In surround sound they correspond to front left, front right, rear left, rear right, and are numbered 1, 2, 3, and 4 respectively. To output to these channels we typically would output 4-channel surround sound, but we want individual control over each output.

I modified `~/.asoundrc` to create a virtual device "split", locating the audio interface device with `hw surround40:u192K`. This seems to identify the audio interface reliably. Then it creates virtual devices `speaker2`, `speaker3`, `speaker5` and `speaker6` for each channel.

```
pcm.split {
  type dmix
  ipc_key 2048
  slave {
    pcm "surround40:U192k"
    channels 4
  }
}

pcm.speaker2 {
  type plug
  slave.pcm "split"
  ttable.0.0 1
}

pcm.speaker3 {
  type plug
  slave.pcm "split"
  ttable.0.1 1
}

pcm.speaker5 {
  type plug
  slave.pcm "split"
  ttable.0.2 1
}

pcm.speaker6 {
  type plug
  slave.pcm "split"
  ttable.0.3 1
}
```

* We also want to prevent this interface from ever becoming the default audio output of the system (we dont want the birds hearing random error sounds or notifications).

To do this `pactl list short sinks`

Edit `/etc/pulse/default.pa`, comment out all lines with `switch` in them.

Added Startup Application called Set default audio.

## Setting up arduinos

Like the webcams, the arduino devices are by default mapped to `/dev/ttyACM0`, `/dev/ttyACM1`, etc but the order is not always consistent. We create rules in `/etc/udev/rules.d/arduino.rules` to detect Arduino's with the known serial numbers to their boxes using symlinks `/dev/ttyArduino_Box5`, etc.

TODO udev rules

## Setting up 4TB storage drive

We ordered the computer to come with a 4TB HDD. I formatted as exFAT. However, the drive must be mounted to read/write from it. To set it up to automatically mount the drive (to /data) when you start the computer, you can make the mountpoint with `sudo mkdir /data`, give the fet user ownership of it with `sudo chown -R fet:fet /data`, find the UUID of the drive with `sudo blkid`, and then edit `/etc/fstab` with a line that tells fstab to automount the drive.

TODO: relevant line in /etc/fstab

## Set up remote access

The computer is connected to our wireless network 123E.

To give the computer a fixed ip address on the network, go to the router admin page at 192.168.0.1, Setup > Network Settings > Add DHCP reservation and map this computer plump -> 192.168.0.X.

### Setting up ssh

`sudo apt install ssh && sudo service sshd start`

Go to router config at 192.168.0.1, go to advanced > virtual server, and map private port 22 to public port 65456.

## Setting up Google Drive Syncing

TODO: incloud

## Downloading code

* Cloned theunissenlab/pyoperant to /home/fet/code/pyoperant

* Cloned theunissenlab/pecking_analysis to /home/fet/code/pecking_analysis

* Created separate environments for each with `python3.9 -m venv env`

* Copied scripts/pecking_test from chubbyninja to /home/fet/scripts/pecking_test

* Modifying scripts/pecking_test to have a debug_audio command

* Add ~/scripts to PATH and ~/code to PYTHONPATH in ~/.bashrc

## Setting up jupyter notebook

In the pecking_analysis environment (`cd ~/code/pecking_analysis && source env/bin/activate`), install dependencies (`pip install -r requirements.txt`) and then run a notebook with `jupyter notebook --ip 0.0.0.0 --port 8888`. Or `jupyter lab --ip 0.0.0.0 --port 8888`.

TODO: connect to notebook remotely through ssh? dont want to have a notebook publicly accessible
