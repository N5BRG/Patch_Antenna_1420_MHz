# Patch Antenna for 1420 MHz

Copyright (c) 2026 Robert S. Stricklin Jr

This hardware design is licensed under the CERN Open Hardware License Version 2 - Permissive (CERN-OHL-P-2.0).

You may obtain a copy of the license in the `LICENSE` file included with this repository.

## Overview

This design is a Radio Astronomy Patch Antenna intended for operation at 1420 MHz, which is approximately the frequency of the neutral hydrogen spectral line produced by the hyperfine spin-flip transition of hydrogen atoms in space. This signal is commonly referred to as the **Hydrogen Line** or the **21-centimeter Hydrogen Line**.

The goal of this antenna is to provide test signals for testing antennas and possible to be used as the collating feed point with a dish or other antenna reflecting device. It is important that the user realize the frequency of 1420 MHz is a protected frequency and any transmission on this frequency should be done in a shield RF environment like a metal building or the about of emission must be below the limits allowed by local laws. Read astronomy receivers are typically designed to receive signals below 100 dB intensity so the emision for any testing needs to be low so the receiver is not saturated.

Please consider these issues carefully when using this antenna.

The antenna design was targeted and a prototype was built using lower cost FR4 type PCB materials. The prototype testing showed the peak tuned signal was higher than the goal at 1447 MHz. Then the dimensions of the patch were adjusted to better hit the target range. This new version of the antenna has not been built and tested. The files are made available here as a best effort for the user to use if desired.

A graph showing the perfornance of the initial prototype is included. This graph was obtained by using a low cost calibrated NanoVNC.

## Amateur Radio Astronomy

This design was created to support the educational and scientific goals of the Society of Amateur Radio Astronomers (SARA). Additional information about SARA can be found at:

https://www.radio-astronomy.org/

Antennas, Feeds and other technical matters are discussed during SARA's regular monthly Zoom meetings and educational activities.

If you enjoy physics, astronomy, radio astronomy, electronics, and scientific experimentation, please consider joining SARA (https://www.radio-astronomy.org)  and participating in their programs. SARA is an especially good opportunity for students and young people who are interested in science, engineering, and technology. Most participation is conducted online through video conference meetings.

## Acknowledgements

A special thanks to Jose Martinez, KG5YQO for the initial design and prototype milled on a blank copper substrate.

If you use KiCad, please consider making a donation to the project to help support the continuing development and distribution of this outstanding open-source electronic design software. KiCAD version 10 was used to create the attached files.
