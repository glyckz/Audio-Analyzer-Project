# Audio Analyzer

An analog audio analyzer that converts a stereo audio signal into a real-time LED display. The circuit mixes left and right audio channels, separates the signal into low- and high-frequency bands, detects signal envelopes, and drives LEDs based on the audio content.

## Overview

This project was built for ECE 2600 Electronics at the University of Virginia. The system uses analog circuit blocks to process music without a microcontroller or digital signal processor.

The design includes:

- Stereo input conditioning and summing amplifier
- Low-pass and high-pass Sallen-Key filters
- Peak detector stages
- Analog MOSFET LED driver
- PWM LED driver
- PCB-level system integration and testing

## Design Highlights

The analyzer separates audio into two main frequency bands:

- **Low-frequency branch:** approximately 125 Hz cutoff
- **High-frequency branch:** approximately 800 Hz cutoff

The low-frequency branch drives a red LED through a PWM driver, while the high-frequency branch drives a green LED through an analog MOSFET driver.

## Tools Used

- KiCad
- SPICE simulation
- Digilent Analog Discovery / WaveForms
- Oscilloscope and waveform testing
- PCB assembly and debugging

## Final Report

[View the final report](docs/Audio_Analyzer_Final_Report_Kasie_Nguyen.pdf)

## Future Improvements

Possible future improvements include adjustable LED thresholds, additional frequency bands, tunable filters, and a larger LED bar-graph style display.