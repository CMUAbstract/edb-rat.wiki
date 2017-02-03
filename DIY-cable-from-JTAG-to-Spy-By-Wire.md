
Instructions for a DIY programming adapter for EDB and WISP
===========================================================

This is a quick guide for how to put together an adapter used to program the EDB and the WISP energy harvesting device. It converts from 14-pin JTAG header on the MSP-FET programmer to a 4-pin 0.05in single-row header on the EDB and WISP boars (Spy-By-Wire interface). This version requires no PCB. A PCB-based alternative is documented on the [WISP wiki](http://wisp5.wikispaces.com/WISP+Hardware).

Passive (self-powered) and active (FET-powered) options
--------------------------------------------------------

 See FET user manual for two options for making the VDD connection: active (default, described in this guide) and passive (assumes target is self-powered). Passive option is useful when working with EDB -- the FET can be left connected to the WISP while the WISP is powered by EDB or harvested energy. WARNING: some energy interference still exists (leakage to/from WISP), and it has not been measured, so keep your FET connected this in your final experiments.

Parts List
----------

Parts enough for 6. DigiKey and manufacturer part numbers:

    1x    S9014E-50-ND GRPB501VWVN-RC 	CONN HEADER .050" 50POS PCB GOLD 
    1x    AE14G-5-ND   AWG28-14/G/300 	CBL RIBN 14COND 0.050 GRAY 5' 
    6x    ASC14H-ND    1658620-2 	        CONN IDC SOCKET 14POS 15 GOLD
    6x    ASSR14-ND    499252-9 	        STRAIN RELIEF 14POS SOCKET CONN

    Electrical Tape
    Exacto knife
    Soldering supplies

Pinout
------

    SBW          JTAG
     1    GND    9  
     2    RST    1
     3    TST    7
     4    VREG   2

Note: double-check these, because had to do some flipping from the sketchy notes.
Note: I think, on the adapter PCB, the RST and TST labels in silkscrean are flipped. Not sure.

Build steps
-----------

1. Make the red wire be index 1 and match it to the opposite side of the groove on the 14-pin socket.

1. Attach the 14-pin socket with the stress reliever: align the wire as in this picture, check that the metal pins "hug" each wire, and press, first by hand, then use vice, or hit it with something until the two plastic ends are completely joined.

![Step 0](images/Edb-programming-header-step-0.jpg)

1. Isolate the wires from the ribbon cable listed in the Pinout section by cutting the insulation between wires with a knife. Leave the unused wires uncut and together, they will sever as support.

1. Arrange the wires in order, bending as necessary. Cut the length of each wire so that the tips are aligned. Each length will be different. Put solder on each wire right after stripping it, before moving on to the next one, so that the strands stay together.
![Step 1](images/Edb-programming-header-step-1.jpg)

1. Cut 4 pins out of the 0.05 header strip (cut at 5th). Put some solder on the header pins on the side where the wires will go, to make soldering the wires easier.

1. Solder the wires to the header pins.
![Step 2](images/Edb-programming-header-step-2.jpg)

1. Test that there are no shorts between the 4 pins. Connect to FET, test that voltage between Vreg an GND is 3.3v or 3.0v.

1. Use the two "flaps" of the ribbon cable as support on either side of the 4-pin header. Cut to match length. And wrap tightly with electrical tape.
![Step 3](images/Edb-programming-header-step-3.jpg)

1. Test by flashing an application.
