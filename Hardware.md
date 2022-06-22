# Overview

# Microwave generators
## SGS
The nice and shiny generators are SGS. We have a few SGS vectors, meaning they can receive both I & Q modulation to output arbitrary waveforms. This modulation is often provided by an arbitrary waveform generator. To communicate with an SGS you can ~~look up the SCPI commands in the manual~~ use the SGS object in Kollar-Instruments.

## Holzworth
We still love the Holzworths, even though they are crappier than the SGS generators. They have two scalar outputs. Remember to unplug a Holzworth from the computer before you turn it on. 

# Homebrew
## Doubler box
The doubler box is a digitally attenuated frequency doubler, designed and assembled by Jeffrey Wack (jeffwack111@gmail.com) in the summer of 2021. The box has two modes, "bypass" and "doubler." In both modes the signal is first attenuated below the target power. Then it is optionally doubled and filtered before being amplified to the target power. The amplification is always by a fixed amount, meaning the output power is determined by the attenuation at the first step.
![schematic](https://user-images.githubusercontent.com/54071722/175060979-8347c909-61f5-46a8-a2bd-b237532effca.jpeg)
Above is the schematic you will find inside the box itself. Look in Z:\Datasheets\Doubler Box to find datasheets for all individual components.
The doubler box is controlled via serial communication. This can be done using the serial monitor in the arduino IDE, but most likely you will want to send in commands in python, using the library "serial" or something similar. There are examples of how to do this in Z:\Users\Jeffrey\doubler box\python scripts

## Temperature logger

## Temperature stabilized box

# Arbitrary waveform generators
An AWG is a digital-to-analog converter that we use to create pulse shaping envelopes. Ours is called the HDAWG.

# Analog-to-digital converters 
The measurement computers have analog-to-digital converters used to read low-frequency data