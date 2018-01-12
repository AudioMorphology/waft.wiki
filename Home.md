# Waft Wiki

## Overview

Waft is a LIDAR-based gesture controller in Eurorack format.

It is based around the VL6180x Time Of Flight controller, which measures distances by firing out a low-power laser, and recording the round-trip (Time Of Flight) delay.

Waft generates two CV and two Gate outputs:

* CV1 - a 2v Range, quantised to a series of selectable scales
* CV2 - a 4v Range, not quantised
* Gate 1 - On if any object detected
* gate 2 - On triggered by movement only

In addition, a CV Input can be mixed with CV2, thus the Waft controller can be used to modulate a CV input.

 