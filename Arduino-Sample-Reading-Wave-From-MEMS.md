The IM69D130 Microphone Shield2Go is a standalone break out board with Infineon's Shield2Go formfactor and pin out. You can connect it easily to any microcontroller of your choice which is Arduino compatible and has 3.3 V logic level (please note that the Arduino UNO has 5 V logic level and cannot be used without level shifting).
For additional details about the board please have a look at [Arduino Getting Started](Arduino-Getting-Started).

This board uses I2S and will block the SPI ports of the Shield2Go as they are redefined to be compatible with the Shield2Go formfactor.

Overall, the following SPI - I2S pin matching is in place:

* SPI:MISO -- I2S:DATA (INPUT)
* SPI:SCK -- I2S:BCLK
* SPI:SS -- I2S:LRCLK

However, every Shield2Go is directly compatible with Infineon's XMC 2Go and the recommended quick start is to use an XMC 2Go for evaluation. Therefore, please install (if not already done) also the [XMC-for-Arduino](https://github.com/Infineon/XMC-for-Arduino) implementation and choose afterwards **XMC1100 XMC2Go** from the **Tools**>**Board** menu in the Arduino IDE if working with this evaluation board. To use it, please plug the IM69D130 Microphone Shield2Go onto the XMC 2Go as shown below.

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/IM69D130_S2Go_w_XMC2Go.png" width=250>

### Example
Before you can use the examples, ensure that you have installed Arduino as described [here](https://www.arduino.cc/en/Guide/Guide). Moreover, the [XMC-for-Arduino](https://github.com/Infineon/XMC-for-Arduino) integration is needed for the XMC 2Go and ensure that you have followed the instructions provided [here](https://github.com/Infineon/XMC-for-Arduino). Especially, ensure that you integrated the XMC boards into the Arduino IDE and that you have installed the [SEGGER J-Link](https://www.segger.com/downloads/jlink) software from the official [source](https://www.segger.com/downloads/jlink).
Moreover, ensure that you select the `XMC1100 XMC2Go` board from the Arduino IDE if you compile the examples.

#### Example `sampleReadingWave`
This example shows how to stream data via the serial interface for a single microphone and store the output via a Python script as a `.wav` file. 
Just follow the instructions provided in the `sampleReadingWave.ino` file and upload it to the board by pressing the `Upload` button. Afterwards, please check that you have installed `Python 3` as a dependency. If you do not have it installed, you can get it from [here](https://www.python.org/download/releases/3.0/) and install it. We need the pySerial library, i.e. install it via pip with `pip install pySerial` if you do not have it.

Now open the file `waveSerialSplits.py` and add the correct `COM` port in:

```Python
# Global settings of for the serial port
comPort = "COM3"
baudrate = 1000000
```

If you change the baudrate, this needs to be adapted as well. 
Please kindly note that `COM3` is only an example for a Windows based system and the correct port is dependent on the assignment by your operating system.

Now execute the Python script via `python waveSerialSplits.py` and if you would like to finish recording, just abort the script.

If you want to change the output file name, just adapt the following line:

```Python
# Open a wav file
wavFile=wave.open("output.wav", "w")
```
Wave file related values, e.g. if you would like to change the sample rate, can be changed here:

```Python
# .wav params
nchannels = 1
sampwidth = 4
nframes = 0
sampleRate = 11000
```

Please be aware that the sample rate is the rate of the actual sampling - if you have overflow or loose values, the actual sampling rate will be lower.
This will lead to a wrong playback speed as the actual sampling rate does not match the selected one.

You can now play the recorded file, e.g. `output.wav` in this case, with Audacity from the example folder.

## Known Issues and Additional Information

### Sampling Rate
Sampling rate can be too high to transfer the collected data via the serial interface. The XMC2Go has a maximum baudrate of around 1 MBaud and if the data cannot be transferred accordingly, an overflow will happen. This can be checked in the examples, but currently a maximum sampling rate of 11 kHz for a single microphone is possible with the provided examples.

