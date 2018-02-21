### Design Goals

I decided to develop this controller having come across a demo on the Adafruit website of their VL6180x board and, as Adafruit often do, they were also giving away example code for controlling it from an Arduino over the I2C bus.

It seemed to me that something that could measure distances accurately up to a range of around 20-30cm could be used to translate distances into voltages that could be used to control various aspects of an analogue synth.

I hacked together a simple proof of concept on breadboard, and a video of that effort can be found here: [First Prototype](https://vimeo.com/203705197)

Following that, I moved to strip board, and did a bit more work on the buffering and interface circuitry: [Second Prototype](https://vimeo.com/205761859)

