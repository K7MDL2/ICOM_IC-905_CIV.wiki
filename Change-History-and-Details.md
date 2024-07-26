This page captures details about the changes. Newest info is at the bottom.

Dev update details:   This is work in progress, changes can happen fast!   You can scan the details below for the major work items checked in.

July 1 2024 formal start

Pulled in my Teensy SDR code and stubbed out audio and spectrum and PLL related code. Running the code on one of my Teensy SDR chassis (7" for now) since it has all the hardware needed.  I copy the extracted CI-V bus radio frequency into VFOA on the SDR chassis for display.  The encoders and switches change things on the display thinking it is still an SDR, but they have no effect today. Next steps are to extract other radio settings of interest and pull in the Band decoder project code. Key features I want first up and band menu select, VFO A and B display and control with the VFO knobs, display mode, filter, and then add ability to control the radio more fully. Buffered IO hardware will be added to control antennas, transverters and amps.

In the case of at least the IC-905, can extract time from the USB ch 'B' NMEA data strings and update clock and Grid square on my display.  Currently time is form PC over USB when programmed or when ENET is enabled, NTP.  The GPS will work offline so is desireable to use.  Possible the grid square is already in the CI-V but since they show it on the 905 info screens.

Showing stripped down SDR screen with live VFOA from CI-V bus (USB ch'A')

![Showing stripped down SDR screen with live VFOA from CI-V bus (USB ch'A')](https://github.com/K7MDL2/ICOM_IC-905_CIV/blob/main/Pictures/20240703_234200.jpg)

Band Select screen configured for IC-905 supported bands. Can be configured for 160M through 122Ghz for other radios with or without transverters

![Band Select screen configured for IC-905 supported bands. Can be configured for 160M through 122Ghz for other radios with or without transverters](https://github.com/K7MDL2/ICOM_IC-905_CIV/blob/main/Pictures/20240703_234354.jpg)

GPS NMEA strings from USB ch 'B'

![GPS NMEA strings from USB ch 'B'](https://github.com/K7MDL2/ICOM_IC-905_CIV/blob/main/Pictures/905%20NMEA%20data.jpg)


July 5, 2024

Significant rework done though still quite messy from pulling in differnt project's code.  Lots to weed out and clean up.

You can now use touch or an encoder to control VFOA and change bands. So VFOA is now 2 way.  Change the radio dial and this box's VFOA will stay synced.  Mode and Filters are received but not yet dealt with fully.

This code update replaces the previous CI-V library with CIVMasterLib library found at https://github.com/WillyIoBrok/CIVmasterLib. It was not that bad to swap out but getting the send VFO frequency code to work was a challenge.  It wants const uint8_t values in the writemsg fucntion and bytes in reverse order with a length byte at the front. Changes had to be made to the library and my frequency formatting code to account for the 905 using a 6 byte frequency message on bands 10GHz and higher, 5 bytes on lower bands.  Also replaced several unsigned longs with uint64_t to handle frequencies above 2.4Ghz.  Some of the higher level library fucntion I tried were causing slow perf so for now I am sticking with building my own as I need them.  The basics stuff seems to work fast enough. 

Code is in place to pass theough both direction CI-V data so you can run WSJT-X.  If you you use the encoder to change frequency it causes WSJT-X to panic and offer a retry. The long term answer is probably to have this box be a separate CI_V address but more study is required.  The library does have some code to handle multiple radios on the bus.

In SDR_Data.h I edited the Bandmem table defaults to turn off transverter support on IC-905 native bands.  I had to disable the SD Card coifig as it was overriding the changes. Need to sort that out.

Other than the removed spectrum and audio related functions, the screen is not updated but should work well as-is until time for a new layout.  The database allows for multiple layouts so just takes time to figure new xy cordinates and sizes.

Still have to cut in band decoder logic and UI though I may do a simpler version instead.

Hooking this box up is simple.  Plug a USB Type-A cable into the Teensy 4.X host board. The other Type-C end goes into the IC-905. The IC-705, IC-9700, and maybe other radios should work by changing the CI-V addresses in the code.  Will extract that to a config file later.  Optionally you can have a PC connected to the main Teensy USB port (micro connector), used for programming and debug but there are 3 USB serial ports active.  The 2nd is for CAT to programs like WSJT-X.  The 3rd is the IC-905 GPS NMEA data streaming.  I use NMEATime2 to use this data to compute grid square and keep the PC time sync'd.

In theory it can work without any screen or encoders and act just as a band decoder once that code is added.  A read-only Screen at minimum, could be an OLED, or character LCD even. I think the touch screen, switches, and encoders will offer good value for things like CW macros, quick bands changes, more accurate touch tuning, less menu hunting.  Things like external amp temp and power can be read and displayed, perhaps over hardware serial or i2C bus connections.

On my GitHub is a fork of the CIVMasterLib repo @ https://github.com/K7MDL2/CIVmasterLib with my modifications for the 905 and bands > 2GHz.  You can copy them to your normal Arduino libraries folder.  I expect they will need further udpates as I go, especially as I add higher level command support.

7/8/2024 : Made several fixes.  Can now bidirectionally tune from either end on all bands including 10Ghz, followsws the configured band map.  The SD card config read at startup is bypassed until dev changes are stabilized more.  Next up are getting mode and filter to align.  There is a long list of settings and status stuff that I could sync with the radio (both directions) given time to code it up, mostly now a matter of priority order vs time vs usefulness.

7/11/2024 : Moved CIV function calls into CIV.cpp/CIV.h.  Can extend comms with the radio in the CIV file and unclutter the main .ino file some.
Now decoding radio and filter setting messages from the radio. The mode is now displayed on touchscreen.  Will do the same for filter and be send the mode and filter to the radio.

7/18/2024 : Mode now stays in sync between radio and remote, either side can initiate change and it is remembered. ThE remote stores the last used mode and frequency and other parameters on each band change to the SD card. it is read upon startup and each band change will set the radio. If you just send a new band frewuency to the radio the radio will not change the mode so theremtoe must remember it. Using the bandstack value for each band is probably a way to make the radio's last used mode and filter apply, let the remote follow. For noW the radio will follow the remote. If you change bands, freq, or mode (or any combo like on band change) from the radio side, the remote will follow. Next up is to get the filters working the same. One can go on and get every radio parameter but I think I will focus on the most used stuff, maybe some memories.  But first need to set up the band decoder GPIO outputs per band for relays, PTT breakout.

7/20/2024 : Mode and Filter control sync to radio both directions.  Filters changed to FIL1, FIL2, FIL3. Mode list on remote now has XXX-D for appropropriate modes (LSB-D, USB-D, AM-D, FM-D). Just spin the encoder to set the radio to the last known mode and filter and data. DATA mode status icon updates anytime a -D mode is active. Modified the bandmem table to record filter anbd data for each VFO and mode (3 per band). Also for the current band the modelist table stores the current filters associated with each mode. The current mode/filter/data is stored per band. When possible the radio mode/filt/data is retrieved first. At startup I read all 3 band stack filters for each of the radios bands. Any transverter bands will use the table defaults to start with. This helps populate the per band settings to be closer to the radio stored values. This will need to be extended for IC705.  Other things like the bandstack message frequency digits (5 vs 6 bytes long) for will change as well.

7/23/2024 : Major fixes for ATTN, Preamp operation and their buttons and icons. Turning on one turns off the other. Much work was put into tracking down CI-V bus message errors. Some required delays, most are because they are not applicable in a certain scenario of band and/or mode. On bands > 1296 Preamp and ATTN are not used. For modes some filters or AGC settings are not allowed. Changing modes, filters, or AGC now updates relative to each other and for band. Basically you have a set of allowed values per mode, per band. Almost all settings come from the radio now, not the local dB. They are still stored on the SD card (if available or enabled). At startup the major parameters are collected from the radio. Some radio side changes like AGC, Preamp, and ATTN do not send out a CI=V message on change, you have to query for it. I currently only check on band change. Ideally periodic queries for these type settings would be sent. The Clock can display at local or UTC time. Time and offset comes from a CI-V query along with Lat and Long. Time displayed at UTC or Local is configurable in RadioConfig.h with #define UTC. Can calculate grid square and display it somewhere.   

Added GPIO band decoder output on 8 pins following the Elecraft BCD pattern on the lower 4 bit (0-3). Bit 4 signals HF or VHF bit group (0-3) since some are the same between them.  Configure these pins to be any pattern you want in new RadioConfig.h section with #defines like this:

    #define DECODE_BAND160M     (0x01)   //160M 
    #define DECODE_BAND80M      (0x02)    //80M
    #define DECODE_BAND60M      (0x00)    //60M

and so on to 122G band.

The GPIO pins are also defined in RadioConfig.h Look for a section that looks like this:

    #define BAND_DECODE_OUTPUT_PIN_0    GPIO_SW4_PIN     // bit 0
    #define BAND_DECODE_OUTPUT_PIN_1    GPIO_SW5_PIN     // bit 1
    #define BAND_DECODE_OUTPUT_PIN_2    GPIO_SW6_PIN     // bit 2

The IO pins number themselves are assigned in the motherboard definitions also in RadioConfig.h - Here is a small bit of it:

	#define PTT_OUT1      		   41   	// buffered GPIO digital output pin number for external PTT.  Typically LO (GND) = TX, HI = RX.
	#define GPIO_SW1_PIN            3   	// pin assignment for external switches. When enabled, these will be scanned and software debounced
	#define GPIO_SW2_PIN            4   	// Rev 2 PCBs have an 8x2 header U7 that has Teensy GPIO pins 0-7 on it.  
	#define GPIO_SW3_PIN            5		  // Pins 0 and 1 I try to reserve for hardware serial port duties so assigning pins 2 through 7.

In my shack I can wire this directly to my existing opto-coupler shack band decoder and program that do do about anything with over 20 opto-coupler outputs. For simpler tripod microwave outings with the IC-905 I can package a headless T4.0 in a snmall case and add a suitable interface transistors to drive antenna relays and switch PTT to the right amp.

Tested the Band enable setting in RadioConfig.h to set 6M on.  Here is a section whre I enabled 6M traneveter band.  No need to change the band map value in the bandmem table.  You still need to set the transverter IFband field however (for now).

    #define ENABLE_12M_BAND   0
    #define ENABLE_10M_BAND   0
    // These are transverter bands common to all RF hardware that covers HF bands to 30MHz.
    // The default IF is 10M band defined in the bandmem table in SDR_DATA.h
    #define ENABLE_6M_BAND    1  // if you hardware does 6M then edit the bandmem table in SDR_DATA.h
    #define ENABLE_144_BAND   1
    #define ENABLE_222_BAND   0
    #define ENABLE_432_BAND   1

In SDR_Data.h I changed the IF band from NONE to BAND1296 which the software treats as a transverter band and tune the radio on 1296 but display and reports at 50MMhz. 6M shows in the Band Select and appears properly when cycling up and down bands. VFO is stored separately from the direct 1296 band. So this seems to do exactly as desired.  In the SDR_Data.h bandmem table, besides the xvtr_IF value (BAND1296 here) there is also a dialcal value where you can set any small corrections due to repeatable transverter crystal inaccuracy.  There is a power setting also which is not implemented yet.  Some handy items to finish volume, RF Gain, and RF power for each band.  The last field in each row is a band decode output pattern. The RadioConfig.h pattern described above is written into that field thus stored on SD card also. 
                                                                              
    { "10M",    28000000,    29600000,    28074000, USB, FILT1, DATA_OFF,     28200000, USB, FILT1, DATA_OFF,     29400000,  USB, FILT2, DATA_OFF,     28200000, USB, BW4_0, 4000,  BAND10M,  1, AGC_SLOW,OFF,OFF,OFF,OFF,ANT1, 9,  ATTN_OFF,  0,    0,  PREAMP_ON,   5,  OFF,  NONE,    NONE,    100,   -0,  0xFFFF},
    {  "6M",    50000000,    54000000,    50125000, USB, FILT1, DATA_OFF,     50313000, USB, FILT1, DATA_OFF,     50100000,  CW,  FILT2, DATA_OFF,     50313000, USB, BW3_2, 3200,  BAND6M,   1, AGC_SLOW,OFF,OFF,OFF,OFF,ANT1,10,  ATTN_OFF,  0,    0,  PREAMP_ON,   5,  OFF,  XVTR1,   BAND1296, 30,   -0,  0x0001},
    { "144",   144000000,   148000000,   144200000, USB, FILT2, DATA_OFF,    144200000, USB, FILT1, DATA_OFF,    144200000,  CW,  FILT1, DATA_OFF,    144200000, USB, BW3_2, 3200,  BAND144,  1, AGC_SLOW,OFF,OFF,OFF,OFF,ANT1,10,  ATTN_ON,   1,    3,  PREAMP_ON,   5,  ON,   NONE,    NONE,     10,   -0,  0x0002},
    { "222",   222000000,   225000000,   222100000, USB, FILT2, DATA_OFF,    222100000, USB, FILT1, DATA_OFF,    222100000,  CW,  FILT1, DATA_OFF,    222100000, USB, BW3_2, 3200,  BAND222,  1, AGC_SLOW,OFF,OFF,OFF,OFF,ANT1,10,  ATTN_OFF,  0,    0,  PREAMP_OFF,  5,  OFF,  XVTR3,   BAND10M,  10,  -10,  0x0004},
    

When changing to an IF band the database values are sent. Today this is mode, filter, data, agc, preamp, attn and vfo A.  Apart from VFO, as a consequence of making the radio the master source, these parameters are normally read from the radio on band change ignoring the database copy. When a Xvtr band is active is marked as "Dirty". When the same band as the IF band is later called up, the database is searched to see if that band is an IF band, and if so, is the Dirty value set. If true, then then stored values are sent to radio to reset the band values which will still have the Xvtr values.  This works when the radio behaves the same but 2 different time I have seen the mod mode not change with band changes.  So to keep things straight, the remote is the master. At startup the Band Stack values are collected and they can be leveraged by the remote Band Stack. In general, the stored values now rule for all bands Xvtr or not, major parameters are always sent to the radio.  This seems to work pretty good, fast and no bus errors so far now that the invalid settings combos have been sorted.

7/24/2024 : Added setDTR(bool state) function. sets state on the USB Host serial port DTR line.  Configure the radio menu item USB SEND/KEYING -> USB SEND to USB (A) DTR.  Pressing the XMIT button, or a PTT button on the remote (if configured) will cause the radio to TX.  Added polling for RX/TX state and when it changes updates the remote display and PTT (TX) status.  This will pick up the case of going into TX at the radio side.  The TX state can now be used for band decoder PTT breakout per band, next up.

7/26/2024 : Borrowed an IC-705 to test with.  Worked with minimal changes.  Added W-FM to mode list. Fixed a mode and model list filter tracking bug when changing bands. Added CIV_ADDR and a list of modern radio model CIV addresses to RadioConfig.h.  Have not tried BT Serial mode yet just USB.  GPS data on USB Host ch 'B' works int eh 705 same as the 905 including position and date/time.  

