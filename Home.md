# LPD3806 optical encoder
Cheap Chinese encoder with two AB channels with output open colector
![LPD3806](https://www.kinowheels.com/wp-content/uploads/2017/05/rotaryencoder_02.jpg)

## Standard connection with open collector
![](https://3l4sbp4ao2771ln0f54chhvm-wpengine.netdna-ssl.com/wp-content/uploads/2015/12/Open-Collector.jpg)
<br>
The most common connection of cheap encoders.
For reliable results, where each pulse counts, this connection is unsuitable. 
<br>The signal is sensitive to interference. Parasitic pulses are then induced in both channel A and channel B, and this affects the encoder position evaluation.

## Signal interference
![](https://www.phidgets.com/docs/images/7/79/Differential_pulses.jpg)
<br>
[www](https://www.phidgets.com/docs/Encoder_Primer)
<br>
An interference signal is induced on the cable line near induction devices (stepper motors, switched power supplies, ...)<br>
Here's a lot of worries and even more sleepless nights why the device works strange.
<br>
## Protection against interference = DIFFERENTIAL LINE DRIVER
![](https://3l4sbp4ao2771ln0f54chhvm-wpengine.netdna-ssl.com/wp-content/uploads/2017/02/03-TTL-output-uses-differential-wiring-A-and-A-bar-B-and-B-bar-to-cancel-noise-01-768x429.jpg)
<br>[www](https://www.motioncontroltips.com/what-is-ttl/)
<br>
<br>Protection against interference has long been devised. It is used by data transfer protocols. For example, RS-422, RS-485, twisted-pair Ethernet, PCI Express, DisplayPort, HDMI and USB.
<br>Simply invert the signal
<br> Example see: [Protection interference](https://en.wikipedia.org/wiki/Differential_signaling)
<br>Original channels A, B, we extend the inverted signal to A, A-, B, B-
two wires will be added, but the signal transmission will become more resistant to the interference leader.

## How to do it hardware?
There are many manufacturers who produce chips specifically designed for this purpose.
The simplest and cheapest is:
transmitter - SN75ALS191DR
receiver - SN75157DR