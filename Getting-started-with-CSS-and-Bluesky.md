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

Detector and motor controls are located here.  In the purple box to the left, one can change the VLM parameters.  These have no effect on either an XRF or XANES scan.  The sample motion is controlled by the parameters in the blue box:  X and Y are the directions perpendicular to the beam and Z brings the sample into and out of the focus of the VLM.

### XRF Scanning
Accessible from the Home screen through the "XRF Scans" button:
![XRF scan GUI example](https://github.com/NSLS-II-SRX/docs/raw/master/_static/scan-broker-example.png)

### XANES Scanning
Accessible from the Home screen through the "XANES Scans" button:
![XANES GUI example](https://github.com/NSLS-II-SRX/docs/raw/master/_static/scan-broker-xanes-example.png)

## The Bluesky user interface at SRX
![bluesky screen shot with plots](https://github.com/NSLS-II-SRX/docs/blob/master/_static/bluesky-screenshot-example.png)
