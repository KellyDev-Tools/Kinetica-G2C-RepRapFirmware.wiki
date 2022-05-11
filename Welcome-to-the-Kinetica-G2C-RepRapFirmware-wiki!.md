I intend to re-implant the hardware definition for the abandon Panucatt Kinetica G2C

In reading the the original changes [here(https://github.com/Panucatt/RepRapFirmware)](https://github.com/Panucatt/RepRapFirmware) I noted several unnecessary modifications and breaks in maintainability and consistency with the design of the RepRapFirmware.

Any Help on this front will be appreciated. Please contact me if you would like to help.
Needs:
* People willing to test Firmware on there printer?
* Experienced in coders.

My Reasons:
* I have this board installed in a modified [Reliabuild RB2](https://reliabuild3d.com/product/rb2-unassembled-frame-kit-rigidbot-2/).
* I Really want a 3.0+ firmware with new features (Stall detection) (Motion sense Kinematics)+.
* I want a new WebControl interface.

## Dev Pattern
All changes will Match Duet3D's current Patterns/Preferences for code style.
New Functionality other then the bare hardware requirement will not be permitted.
Branch names will reflect the <current Duet3D dev branch name>-G2C.
* Current dev branch 3.4-dev-G2C
G2C commits are added via rebase workflow 