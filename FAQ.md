### How do I start Bluesky?
In the terminal window, type: `bsui`.

### How do I change energy?
Changing energy at SRX requires a coordinated movement of our insertion device--an undulator--and our Si(111) double-crystal monochromator (DCM).  The photon energy is changed by typing the following at the ‘Bluesky’ prompt:

    BlueSky@SRX [1]: energy.move(8)

    BlueSky@SRX [2]: peakup_dcm()

We also provide commands to set the energy in a functional way, for example, to set the energy to 300 eV above the Fe K edge:

     BlueSky@SRX [1]: Fe_K=getbindingE('Fe','k')
     
     BlueSky@SRX [2]: Fe_K
     Out[2]: 7112.0
     
     BlueSky@SRX [3]: energy.move(Fe_K+300);peakup_dcm()

(Note that `energy.move(<E>)` will accept the photon energy, E, in either eV or keV.)  If no element edge is specified, `getbindingE()` will print a list of the edges and return the highest-yield edge that is accessible at SRX:

     BlueSky@SRX [4]: Fe_K=getbindingE('Fe')
     edge    energy [eV]     yield
     k        7112.00        0.355
     l1        846.10        0.001
     l2        721.10        0.0036
     l3        708.10        0.0063

     BlueSky@SRX [5]: Fe_K
     Out[5]: 7112.0
    
     BlueSky@SRX [6]: U_L=getbindingE('U')
     edge    energy [eV]     yield
     k       115602.00        0.97
     l1      21758.00        0.168
     l2      20948.00        0.467
     l3      17168.00        0.489

     BlueSky@SRX [7]: U_L
     Out[7]: 17168.0


### How do I change the energy ROIs?

ROIs for the SDD may be set in the GUI (Refer to the aquamarine box in the center of the SRX Home screen.) or on the command line:

    BlueSky@SRX [1]: setroi(2,'Zn','ka1')
    ROI2 set for Zn-ka1 edge.

if no edge is specified, the highest-energy edge accessible at the current energy is selected:

    BlueSky@SRX [2]: energy.move(7300)

    BlueSky@SRX [3]: setroi(1,'Fe')
    ROI1 set for Fe-ka1 edge.

### How do I launch an XRF map?
**Method 1:**

Use the following command with an appropriate starting point, step size, and number of steps for your sample.  Aliases and calculations are allowed in the intervals provided to the scan.

    BlueSky@SRX [1]: RE(hf2dxrf(xstart=27.300, xstepsize=0.001, xnumstep=10, ystart=24.000, ystepsize=0.001, ynumstep=10, acqtime=1.0, numrois=3)

**Method 2:**

Enter your scan parameters in the CSS GUI (note: all checked scans will be executed.):
![scan broker window](https://github.com/NSLS-II-SRX/docs/blob/master/_static/scan-broker-example.png)

and type:

    BlueSky@SRX [1]: RE(hf2dxrf_ioc(numrois=3))

Scan parameters can be copied from within Bluesky.  To copy the parameters from Scan 1 into Scan 2:

    BlueSky@SRX [1]: copyscanparam(1,2)

### How do I launch a XANES scan?
**Method 1:**

Use the following command with an appropriate energy range and increment for your sample.  Aliases and calculations are allowed in the intervals provided to the scan.

    BlueSky@SRX [1]: Fe_K = 7112.0

    BlueSky@SRX [2]: RE(xanes_plan([Fe_K-100, Fe_K-20, Fe_K+50, Fe_K+150], [2.0,1.0,2.0], samplename='Fe Foil', filename='FeFoilStd',acqtime=1.0, roinum=1))

**Method 2:**

Enter your scan parameters in the CSS GUI (note: all checked scans will be executed.):
![xanes scan broker example](https://github.com/NSLS-II-SRX/docs/blob/master/_static/scan-broker-xanes-example.png)

and type:

    BlueSky@SRX [1]: RE(hfxanes_ioc(roinum=1))

Scan parameters can be copied from within Bluesky.  To copy the parameters from Scan 1 into Scan 2:

    BlueSky@SRX [1]: copyscanparam(1,2)

### There is no signal.  What can I do?
Make sure that the shutters are open.  Check the status of these on either the hutch or in the top right-hand corner of the SRX CSS Home screen.

### The signal is weak.  What can I do?
Check the pointing of the x-ray beam entering the focusing mirrors:

    BlueSky@SRX [1]: retune_undulator()

    BlueSky@SRX [2]: peakup_dcm()


### There is too much signal (The peak in the energy spectrum on the SDD is far above 10 000.).  What can I do?
Use the ‘detune’ keyword:

    BlueSky@SRX [1]: Fe_K = 7112.0

    BlueSky@SRX [2]: RE(xanes_plan([Fe_K-100, Fe_K-20, Fe_K+50, Fe_K+150], [2.0,1.0,2.0], samplename='Fe Foil', filename='FeFoilStd',acqtime=1.0, roinum=1, detune = 0.080))

### My energy scans or time-resolved XRF maps suffer from the downtime associated with the cryocooler.  What can be done?

The cryocooler will automatically refill once every 8-10 hours.  All scans will automatically pause and wait for the beam conditions to return to normal.  In some cases, this pause may interfere with time-resolved measurements or, through the cooling of the monochromator mechanics, energy scans.  If this is a concern, the cryocooler can be triggered manually, assuring that it will not refill for 8-10 hours.  To do this, issue the following command:

    BlueSky@SRX [1]: cryofill()

### The sample stages are not reliable/take a very long time to settle into position.  What can I do?

If the sample stages are bumped during sample changes or compressed air pressure is lost, they may lose encoder counts or become "dephased," meaning that the drive pulses do not properly actuate the stage.  In this case, one may re-phase and re-home the stages.  The complete procedure is accomplished through the pink box on the right-hand side of the SRX CSS Home screen. The order for using these should be as follows: "Phase motors", home Y, move Y to 2 mm, home X.  Be very careful when re-phasing the motors as they may 'jump'.  Delicate samples should be removed and check the set-up for possible collisions .  The motors may be re-homed without re-phasing them, if needed.

### Where is my data?
The raw data is collected and stored in the beamline database; however, user friendly data should be found here:
`/nfs/xf05id1/userdata/<NSLS-II user cycle>/<SAF number>_<PI surname>`.  For example, `/nfs/xf05id1/userdata/2017_cycle1/301032_Thieme`.

### How do I analyze my data?
**XRF**

For XRF data, we recommend the NSLS-II-developed package [pyXRF](https://github.com/NSLS-II/PyXRF).  To prepare your data for this, navigate to your data directory and start an ipython session:

    cd /nfs/xf05id1/userdata/2017_cycle1/301032_Thieme
    source activate pyxrf
    ipython
    In [1]: from pyxrf.api import *

    In [2]: make_hdf(<scan number or uid>,file=<filename>)

where the <scan number or uid> is the identifier reported earlier from Bluesky and <filename> is chosen by the user to have some special relationship to the data.

The resulting HDF5 file can be loaded into pyXRF.

**XANES**

The XANES/EXAFS text files that are produced at the beamline can be used with [Athena](https://bruceravel.github.io/demeter/) and [SIXPACK](https://www.sams-xrays.com/sixpack).  Athena can be started by typing `dathena` into a terminal window on the analysis computer.