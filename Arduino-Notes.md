Old notes, probably from Tyler. Feel free to update...
# arduino tutorial
1. Initialize ArduinoInterface with device name and baud_rate
2. Config write with _config_write(channel) then write with _write_bool(channel, True)
3. Config read with _config_read(channel) then read with _read_bool(channel)
4. Accessing an output pin on two python terminals works well. Only issue is the config_write command causes it to go to OFF state (equivalent to calling _write_bool(channel, False))
5.