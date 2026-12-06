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

## Definitions

| Term | Definition |
|---|---|
| PPQN | Pulse per quarter note |
| MIDI Clock | synchronization clock, runs at a rate of 24 per quarter note (PPQN) |
| beat | 6 MIDI Clocks |
| song position pointer | the number of MIDI beats elapsed since the start of the song |
| internal clock | time-base used internal to the system, typically 96 pulses per quarter note, or 4 pulses per MIDI clock |
