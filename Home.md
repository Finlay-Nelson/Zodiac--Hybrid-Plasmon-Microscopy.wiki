# Scimitar

Scanning Impedance Microscopy In Transmission And Reflection - The Scimitar custom microscope assembly uses localised surface plasmon resonance to construct 3-dimensional impedance maps of a variety of sample types with sub-micron spatial resolutions. The application of electrical potentials spanning a wide range of frequencies modulates the resonances of discrete plasmonic nanostructures, which in turn modulate their optical scattering in a quantitative manner that informs local impedance. A 2/3-dimensional map results from rapid scanning the illuminated region over a sample surface/volume.

A number of different devices have to operate synergistically in order for Scimitar to work effectively. These devices can be divided into those which are interacted with directly from the connected PC, and those which require a DAQ intermediary: 

## Devices

### Agilent 33220A Function Generator. 

<div align="center">
<img src="https://github.com/user-attachments/assets/ae81b367-8f38-4c30-b74c-b2d193fd9c6e" alt="Agilent33220A Function Generator" />
</div>

The 33220A can generate variable edge-time pulses up to 5 MHz. With variable period, pulse width, and amplitude the 33220A is ideally suited to a wide variety of applications requiring a flexible pulse signal. The configuration of this device seen within the Scimitar assembly allows function design manually using the display screen or remotely through the PyVisa library. 

* 20 MHz Sine and Square  waveforms
* Pulse, Ramp, Triangle, Noise, and DC waveforms
* 14-bit, 50 MSa/s, 64 k-point arbitrary waveforms
* AM, FM, PM, FSK, and PWM modulation types
* Linear & logarithmic sweeps and burst operation
* 10 mVpp to 10 Vpp amplitude range
* Graph mode for visual verification of signal settings
* Connect via USB, GPIB and LAN

### Zaber ASR100B120B-T3A Motorised XY Translation Stage & A-MCB2 Controller

<div align="center">
<img src="https://github.com/user-attachments/assets/e1613c55-ace1-4167-9670-4bc592b5863d" alt="Zaber ASR100B120B-T3A Motorised XY Translation Stage" style="float: left; margin-right: 10px;" />
<img src="https://github.com/user-attachments/assets/e885410a-4ff1-407e-9af5-4639d06e5eee" alt="Zaber A-MCB2 Controller" style="float: right; margin-left: 10px;" />
</div>

The ASR100B120B-T3A is a dual-axis linear motorised stage controller with 100mm and 120mm translation along each axis respectively. The accompanying controller allows manual translation of the stage, while the Zaber Launcher software or Zaber motion library can be used for remote stage navigation.
* 

* Physike Instrumente Q-545 Piezoelectric Linear Stage & E-873 Controller

<div align="center">
<img src="https://github.com/user-attachments/assets/f31f228f-9346-4b89-b86c-288a52f6ddc8" alt="Description" style="float: left; margin-right: 10px;" />
<img src="https://github.com/user-attachments/assets/1a6cf84e-74e5-41b9-aa7c-da4c287abf1a" alt="Description" style="float: right; margin-left: 10px;" />
</div>

* Vortran Stradus660 Laser Diode

![image](https://github.com/user-attachments/assets/6d561daa-9a06-451e-a768-014fd25b8e43)

* National Instruments USB6349 DAQ

![image](https://github.com/user-attachments/assets/f7864876-2027-48a5-9c65-5740292a925a)

* Thorlabs CCS200 Spectrometer

![image](https://github.com/user-attachments/assets/4ec87df4-8656-4efb-b184-f5242442a550)

## DAQ Devices - Digital Output
* SLS205 - Toggle Shutter Activation
* 33220A - Toggle Output Status
* Stradus600 - Digital Modulation
* CCS200 - Spectrometer Acquisition

## DAQ Devices - Analogue Input
* Photodiode (Transmission)
* Photodiode (Reflection)
* Photodiode (SLS205 Power Meter)
* 33220A (Signal Output)
* 
