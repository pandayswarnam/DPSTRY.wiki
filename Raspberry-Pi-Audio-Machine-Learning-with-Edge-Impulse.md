In this tutorial you learn how to do use our I2S microphones together with a Raspberry Pi and [Edge Impulse](https://www.edgeimpulse.com/) to easily create and deploy powerful audio Machine Learning applications.

## Requirements
The first step is to go through [this guide](Raspberry-Pi-Getting-Started) and make sure that I2S is running on your Raspberry Pi and the I2S microphone is connected.

## Getting Started with Edge Impulse

### Create an Edge Impulse account
Go to [this page](https://studio.edgeimpulse.com/login) and create an Edge Impulse account.

### Explore Edge Impulse and create a project
Edge Impulse is very [well documented](https://docs.edgeimpulse.com/docs). Read through the documentation to understand how to create a new project.

### Add your Raspberry Pi as Edge Impulse device
The Raspberry Pi with our I2S microphone can be added as an input device for your Edge Impulse project. Please follow [this guide](https://docs.edgeimpulse.com/docs/raspberry-pi-4) to understand how this can be done.

- Run the `edge-impulse-linux` command with the `--disable-camera` option:
```
edge-impulse-linux --disable-camera
```
- Use the arrow up/down keys to select `snd_rpi_i2s_car - snd_rpi_i2s_card` as microphone.

### Get started
Navigate to one of the Edge Impulse examples for Raspberry Pi, e.g.
- [Responding to your voice](https://docs.edgeimpulse.com/docs/responding-to-your-voice)
- [Recognize sounds from audio](https://docs.edgeimpulse.com/docs/audio-classification)