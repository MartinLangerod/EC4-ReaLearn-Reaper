# **EC4-ReaLearn-Reaper**

Example mappings for using *Faderfox EC4* as a 14-bit MIDI-controller in *Reaper* with Helgoboss's *ReaLearn*-plugin.

*Created 03.01.2024 - by Martin Torvik Langerød*  



   
**---------------------------**  
**General instructions / info**  
**---------------------------**

Here are the files you need in order to use *Faderfox EC4* as a 14-bit MIDI controller in *Reaper*, utilizing *ReaLearn* (by Helgoboss):

1) The *.syx*-file must to be loaded / sent to the FaderFox EC4 through the online editor
(use Google Chrome and find the appropriate link [here](https://faderfox.de/ec4.html).

2) The *.json*-file must be loaded into ReaLearn on a track in your project. Save it as a preset in your startup template, and the controller is ready for use without any hassle. 


On the *Faderfox EC4*, only Setup 1 (SE01) is used.

In a setup, there are 16 groups (1-16). 
Group 1 and 2 use CC 0–15 and CC 16-31 on MIDI channel 1
Group 3 and 4 use CC 0-15 and CC 16-31 on MIDI channel 2 
... and so on, up to and including channel 8. 
Channel 9-16 is used for the push buttons, corresponding to the mappings on channel 1-8.

All controls are configured to send 14-bit MIDI, so you have over 16000 values from lowest to highest parameter value. 


   
**------------**  
**MAPPINGS**  
**------------**

The mappings are as follows: 

***ROTARY ENCODERS***: 

*Groups 1-15*: 
- Vol (Volume for the 16 first tracks)
- Pan (Pan for the 16 first tracks)
- EQ (Amp, freq. and Q for 4-bands + freq. for LPF+HPF + amp. for Low+High Shelf)
- Dyn (various controls for ReaComp and ReaGate, split in half)
- SndA (Send A on the first 16 tracks)
- SndB (Send B on the first 16 tracks)
- SndC (Send C on the first 16 tracks)
- SndD (Send D on the first 16 tracks)
- T1.. (Send A, Send B, Pan and Volume for track 1-4)
- T5.. (Send A, Send B, Pan and Volume for track 5-8)
- T9.. (Send A, Send B, Pan and Volume for track 9-12)
- T13. (Send A, Send B, Pan and Volume for track 13-16)
- SMPL (controls for 16 ReaSamplomatic5000 parameters + EQ and distortion)
  (Effect chain must be ReaSamplomatic5000m > ReaEQ > Waveshaping Distortion)
- KNTK Controls for open instance of NI Kontakt, parameter 0-15. Should be mapped.)
- MCRO (unmapped, intended for macro plugin / script - must be mapped)


***PUSH ENCODERS***:

*Groups 1-15*: 
- Vol: push button toggles volume between 0 dB and -inf dB
- Pan: push button reset pan to center. 
- EQ: push button resets amp to 0., freq and Q to evenly spread/balanced values. 
- Dyn: push buttons does a lot of different things with controls, try it out.
- SndA: push buttons toggles send volume between -inf dB and -18dB
- SndB: push buttons toggles send volume between -inf dB and -18dB
- SndC: push buttons toggles send volume between -inf dB and -18dB
- SndD: push buttons toggles send volume between -inf dB and -18dB
- T1..: does the same thing as described above under vol, pan and sendX
- T5..: does the same thing as described above under vol, pan and sendX
- T9..: does the same thing as described above under vol, pan and sendX
- T13.: does the same thing as described above under vol, pan and sendX
- SMPL: push buttons does a lot of different things with controls, try it out. 
- KNTK: push buttons toggles between two very arbitrary values, should be adjusted. 
- MCRO: unmapped, intended for macro plugin / script - must be mapped.

*Group 16 (MSTR) is a bit complex and very much adapted to my workflow:*  
Encoder 1-8 (outside Reaper/ReaLearn): interface controls (I/O levels, 48V etc. via OSC)  
Encoder 9: Browse through FXs on selected track, push to close.  
Encoder 10: Turn to bypass all FX on selected track, push to solo  
Encoder 11: Adjusts volume for my Reverb FX bus named "Reverbs", push to toggle 0 / -inf.  
Encoder 12: Sets pan of selected tracks, push to reset to center.  
Encoder 13: Turn to toggle metronome on/off, press to record/stop.  
Encoder 14: Set project tempo (integers), toggle resets to 120.  
Encoder 15: Track selection (scroll), push to arm/unarm.  
Encoder 16: Sets volume of selected tracks, push to toggle 0 / -inf.  
   


**--------**  
***NOTES***  
**--------**

I have struggled and tested a lot with the different feedback and takeover-settings, and I am still not 100% confident I have settled on the correct settings. But it works pretty well now, no major issues (just the occasional jump/glitch when switching directions or doing fast control changes). 

Make sure to make donations to Helgoboss for his amazing work with [ReaLearn](https://www.helgoboss.org/projects/realearn/)!
