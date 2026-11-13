# ps3-bc-patches
IPS patch for the PS2 Emulator on full PS2 hardware PS3 models (CECHA/CECHB) to give the rawest possible video output.

This only impacts video output when the PS2 upscaling option is off and should generally be used in combination with an external upscaler.

**The current list of changes is as follows:**

1. Direct, zero-latency output for rendering resolutions that can be sent as-is, avoiding the typical 2 frames of lag.
2. 480i/576i output over HDMI, this further extends the zero-latency resolutions to everything except 240p.
3. Implemented support for 576p rendering resolution, this allows for forcing progressive scan in PAL50 games.
4. Fixed 1080i handling when the PS2 upscaling option is off and 1080i is not enabled in XMB.
5. PAL games no longer lose their bottom rows, preventing an erroneous 0.35% scale on the vertical axis.
6. Disabled deinterlacing blur on 480i/576i when outputted as 480p/576p, this may make deinterlacing artifacts more apparent but removes vertical blurring.
7. 240p/288p is cleanly linedoubled to 480p/576p, removing the existing vertical blur and unnecessary deinterlacing artifacts.