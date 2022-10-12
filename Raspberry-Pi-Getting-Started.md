Infineon's I2S microphone solutions are compatible with many Raspberry Pi models. Please check below for a full compatibility list.

This guide describes how to easily get started with a Raspberry Pi and the Infineon I2S [stereo microphone Shield2Go](https://www.infineon.com/cms/en/product/evaluation-boards/s2go-memsmic-im69d).

## Compatibility List

| Platform | Compatible |
| --- |:---:|
| Raspberry Pi 4 Mod. B | :heavy_check_mark: |
| Raspberry Pi 3 Mod. B+ | :heavy_check_mark: |
| Raspberry Pi 3 Mod. B | :heavy_check_mark: |
| Raspberry Pi 3 Mod. A+ | :question: |
| Raspberry Pi Zero | :question: |  |
| Raspberry Pi Zero W(H) | :question: |
| Raspberry Pi 2 Mod. B v1.2 | :question: |
| Raspberry Pi 2 Mod. B | :question: |
| Raspberry Pi 1 Mod. B+ | :question: |
| Raspberry Pi 1 Mod. B | :x: |
| Rapsberry Pi 1 Mod. A+ | :question: |
| Raspberry Pi 1 Mod. A | :x: |

## Hardware Setup

* Connect the IM69D130 Microphone Shield2Go to your Raspberry Pi

### Using Jumper Wires

Pin connection:

| Microphone Shield2Go | Raspberry Pi |
| :---: |:---:|
| 3.3V | 3V3 |
| GND | GND |
| DATA | BCM 20 |
| BCLK | BCM 18 |
| CLK | BCM 19 |

### Using Infineon's [Shield2Go Adapter for Raspberry Pi](https://www.infineon.com/cms/de/product/evaluation-boards/s2go-adapter-rasp-pi-iot/)

Use the adapter to connect the microphone Shield2Go as shown in the picture:

<img src="img/rpi_micro_adapter.png" style="max-width:100%;" width="300">

:warning: Make sure to use the **right** slot of the adapter! Only this slot breaks out the I2S interface.

:information_source: The microphone Shield2Go can be combined with [other Shield2Go boards](https://www.infineon.com/cms/en/tools/landing/infineon-for-makers/shield-2go-my-iot/).

## Raspberry Pi Setup

Set up Raspberry Pi with Raspberry Pi OS or similar OS.
Check [this page](https://www.raspberrypi.org/downloads/) for instructions.

You can access your Raspberry Pi either using a monitor and a keyboard or using SSH in a headless setup as described [here](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md).

Now insert the microSD card into your Raspberry Pi and connect the power supply to boot it up.

## Software Installation

To enable I2S on your Raspberry Pi you have to follow a few installation steps. We recommend to follow [this guide](https://learn.adafruit.com/adafruit-i2s-mems-microphone-breakout/raspberry-pi-wiring-test) by Adafruit. The following steps are taken from this guide:

### Update your Raspberry Pi
```
sudo apt-get update
sudo apt-get upgrade
```
afterwards **reboot** your Raspberry Pi.

### Install Python 3 and Pip
```
sudo apt-get install python3-pip
```

### Run the Installer Script from Adafruit
```
cd ~
sudo pip3 install --upgrade adafruit-python-shell
wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/i2smic.py
sudo python3 i2smic.py
```
and follow the instructions given in the script. 

The script will ask `Auto load module at boot? [y/n]`. Please confirm with `y`.

Make sure to **reboot** after running the script.

### Final Check
As a final check run
```
arecord -l
```
if a device named `sndrpii2scard` or similar is listed everything worked as expected.

**Your Raspberry Pi is now ready to work with I2S devices.**

## Next Steps

Check out [this page](Raspberry-Pi-Application-Examples) for application examples.