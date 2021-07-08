This quick guide shows how I solve the problem of false positive signals, which is a common problem in ESP8266 and RCWL-0516 setup.

First of all - I found that these unwanted false positive signals are not inducted by the power and signal lines. So the filters applied to power
is not an remedy. The nature of this false signals is rather in the the radio waves, generated and received by both devices, so I've focused on this area.

But first of all, the brand new RCWL-0516 comes set up with maximum gain I believe, so we need to tune gain to our needs. Lower gain means less sensitivity of the device, but less sensitivity to electromagnetic noises as well.
Tuning the gain is very simple, we just need to solder resistor to R-GAIN place on the PCB, like on picture below.

