# MIDI Clock and Timing

MIDI clock commands fall under the category of real-time MIDI commands. They contain uniform timing information and therefore do not have channel numbers. The commands are:

```
Timing Clock    F8H
Start           FAH
Continue        FBH
Stop            FCH
Active Sensing  FEH
System Reset    FFH
```