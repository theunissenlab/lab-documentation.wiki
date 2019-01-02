Pumpkin now has an external USB sound card because the internal one appeared to die. We had to reconfigure the UDEV file to look for the new sound card, which is a Roccat Juke. 

Kevin said: 
"I replaced the line in analog_audio.rules to see what happens if i try to look for card named juke instead
of that udev file"

Julie sent us this link to asound.conf and analog_audio.rules (it's just the google drive I think) : https://drive.google.com/drive/folders/0B311I0GI0RNPUEZXdzM0Y213WkU?usp=sharing

This is analog_audio.rules:

bash
# NUC
KERNELS=="card[0-9]*", SUBSYSTEMS=="sound", ATTRS{id}=="PCH", ATTR{id}="Analog"