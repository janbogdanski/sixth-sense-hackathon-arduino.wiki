# First part: MatLab / Simulink

## Basics
The purpose of Simulink project is to prepare input data for Arduino part. The audio signal is splitted by frequencies to six channels, decimated to proper sample rate and sent via serial port to Arduino device.

## Scheme
![simulink scheme](https://github.com/janbogdanski/sixth-sense-hackathon-arduino/blob/master/img/simulink-scheme.png)

## Input
Audio file with 44100 samples per second (mp3, wma, wav)

## Filters
6 bandpass filters from FDATool library (Digital Filter Analysis) used to split input signal to six main frequencties, to cover 200Hz - 3kHz range. The widest human ear can recognize frequencies 10Hz - 20kHz, during conversation are used 100Hz - 10kHz. To simulate this the most common set of frequencies was used:
* 500Hz
* 800Hz
* 1kHz
* 1.5kHz
* 2kHz
* 2.5kHz

![simulink frequencies](https://github.com/janbogdanski/sixth-sense-hackathon-arduino/blob/master/img/simulink-frequencies.png)

Each filter is a bandpass filter

![simulink filter](https://github.com/janbogdanski/sixth-sense-hackathon-arduino/blob/master/img/simulink-filter.png)

Example characteristic:

![simulink filter response](https://github.com/janbogdanski/sixth-sense-hackathon-arduino/blob/master/img/simulink-filter-response.png)

## Resample
Output signal should be sampled in 100Hz frequency, so input (44100Hz) have to be downsampled by 441 value

![simulink resample](https://github.com/janbogdanski/sixth-sense-hackathon-arduino/blob/master/img/simulink-resample.png)

## Output
Channels are muxed to vector, which is sent via serial port (COM) to Arduino device
