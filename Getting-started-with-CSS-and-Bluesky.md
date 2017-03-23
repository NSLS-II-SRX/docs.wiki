# The experimental interface
## Control System Studio (CSS) at SRX

### The SRX Home Screen
![SRX home screen example](https://github.com/NSLS-II-SRX/docs/blob/master/_static/home-screen-20170323.png)
The primary user interface for new users, this screen provides basic tools for visualizing samples and surveying them in preparation for scanning, which is accomplished through the Bluesky interface described below.

**TOP LEFT**

A "visible light microscope" (VLM) live image with the approximate x-ray location marked with a cross.  Note that the x-ray beam is more than 30 times smaller than a single pixel in this image.  The full field of view is about 2 mm x 2 mm.  Use this image for rough alignment and to check the limits on the XRF scans that you wish to perform.  The VLM image must be in focus in order to assure that the x-ray beam position is known.

**BOTTOM LEFT**

The energy spectrum of the x-rays detected from the interaction of the x-ray beam and the sample at this position.  The silicon drift detector (SDD) is comprised of three individual detectors, shown here in red, green, and blue.  The light colored green and blue boxes above this read out allow for some control of the detector outside of a scan.  In the green box, one can trigger the detector to get a continuous readout while manually scanning the sample, usually searching for an interesting portion of the sample to investigate.  The blue box is used to control the regions of interest (ROIs) that we use for real time feedback during a scan.  The values here are in units of "channel" where one channel on the SDD is 10 eV.  Set the ROI in a 200 eV window around the emission line of the element of interest.

**TOP CENTER**

Detector and motor controls are located here.  In the purple box to the left, one can change the VLM parameters.  These have no effect on either an XRF or XANES scan.  The sample motion is controlled by the parameters in the blue box:  X and Y are the directions perpendicular to the beam and Z brings the sample into and out of the focus of the VLM; the buttons summon windows for specifying scan parameters, if they are not already open.  The brown box may be used to tweak the beam trajectory, but this is not normally needed.  The light gray box contains the readback from the ion chamber and the transmission diode.  If these stop updating _outside of a scan_ use the reset and trigger buttons to reinitialize them.

**TOP RIGHT**

These are controls related to the very first optical elements of the beamline.  On the far right is the control for the three beamline shutters, of which one normally only controls 'B'.  Green indicates that these are open and red, closed.  The current value for the ring current is shown at the bottom for informational purposes.  The filters are not normally needed and should be out.  The energy displayed corresponds to the Bragg angle of the monochromator.  The top-left group of controls relates to the undulator gap, which will only be used if the beamline must be "detuned," a situation that is restricted to the case where a sample contains a very high concentration of a high-Z element.

**CENTER RIGHT**

The gray buttons invoke more detailed information on the devices named on the button.  The pink box allows the "rephasing" and homing of the X and Y stages, which is necessary if they begin to behave unreliably.  The order for using these should be as follows:  "Phase motors", home Y, move Y to 2 mm, home X.

**BOTTOM RIGHT**

The only motor that should be touched here is the 'SDD X' stage which controls the distance between the sample and the fluorescence detector.  Be very careful when moving this motor as collisions with your sample may be possible and would result in very bad things!

### XRF Scanning
Accessible from the Home screen through the "XRF Scans" button:
![XRF scan GUI example](https://github.com/NSLS-II-SRX/docs/raw/master/_static/scan-broker-example.png)

Enter the parameters for your scans here.  Each "checked" scan will run after the Bluesky command is invoked.  The scans will run in order and higher numbered scans may be queued by checking them while earlier scans are running.

### XANES Scanning
Accessible from the Home screen through the "XANES Scans" button:
![XANES GUI example](https://github.com/NSLS-II-SRX/docs/raw/master/_static/scan-broker-xanes-example.png)

Enter the parameters for your scans here.  Each "checked" scan will run after the Bluesky command is invoked.  The scans will run in order and higher numbered scans may be queued by checking them while earlier scans are running.  _Make sure that the calculated parameters, especially the number of points is reasonable!_

## The Bluesky user interface at SRX
![bluesky screen shot with plots](https://github.com/NSLS-II-SRX/docs/blob/master/_static/bluesky-screenshot-example.png)

Bluesky is a command-line-based user interface that we use to control our scans.  Basic usage can be seen above and on the FAQ page.  A history of all commands typed is maintained and can be accessed by using the 'up' arrow.  Command line completion can be accessed using the 'tab' key.  Typing a partial command followed by a '?' will provide help:

`BlueSky@SRX [1]: RE(hfxanes_ioc?`
`Signature: hfxanes_ioc(waittime=None, samplename=None, filename=None, erange=[], estep=[], struck=True, align=False, harmonic=None, correct_c2_x=True, delaytime=0.0, detune=None, acqtime=None, roinum=1, shutter=True, fluor=True)`
`Docstring:`
`invokes hf2dxrf repeatedly with parameters provided separately.`
    `waittime                [sec]       time to wait between scans`
    `shutter                 [bool]      scan controls shutter`
    `struck                  [bool]      use scaler for I_0`
    `align                   [bool]      optimize beam location on each scan`
    `roinum                  [1,2,3]     ROI number for data output`
`File:      ~/.ipython/profile_collection/startup/91-xanessetup-new.py`
`Type:      function`

