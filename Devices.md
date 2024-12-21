# Devices

A number of different devices have to operate synergistically in order for Scimitar to work effectively including stages, light sources, and accessory devices. These can be divided into those which are interacted with directly from the connected PC, and those which require a DAQ intermediary: 

## Agilent 33220A Function Generator. 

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

## Zaber Stepper Motor XY-Stage

The ASR100B120B-T3A is a dual-axis linear motorised stage controller with 100mm and 120mm translation along its lower and upper axis respectively. The position of a sample mounted within the stage insert is controlled along these axes by rotation of the appropriate lead screw. This can be mediated through supply of a designated end point, or continuous translation until user interruption; whether manually or through software control. With one full rotation of the lead screw equating to 2mm translation, 200 motor steps per revolution, and a microstep resolution of 1/64th of a motor step, the smallest achievable translation of the stage is 0.156um. The stage is also fitted with adjustable magnetic limit switches that enable restricted travel as necessary. The controller's AutoDetect feature ensures that the appropriate settings are configured according to the type of peripheral connected. The A-MCB2 allows manual control of stage position, as well as use of the Zaber Launcher program or custom applications through the Zaber Motion library.

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/e1613c55-ace1-4167-9670-4bc592b5863d" alt="Zaber ASR100B120B-T3A Motorised XY Translation Stage" width="300" />
        <br /><strong>Zaber ASR100B120B-T3A Motorised XY Translation Stage</strong>
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/4bb57dcd-8dbb-4c4c-b61e-1b6cefa9378b" alt="Description" width="300" />
        <br /><strong>Zaber ASR100 Universal Insert</strong>
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/e885410a-4ff1-407e-9af5-4639d06e5eee" alt="Zaber A-MCB2 Controller" width="300" />
        <br /><strong>Zaber A-MCB2 Controller</strong>
      </td>
    </tr>
  </table>
</div>

## Physike Instrumente Piezoelectric Z-Stage

The Q-545 Q-Motion Precision Linear Stage is a small footprint 

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/f31f228f-9346-4b89-b86c-288a52f6ddc8" alt="Description" width="300" />
        <br /><strong>Description</strong>
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/1a6cf84e-74e5-41b9-aa7c-da4c287abf1a" alt="Description" width="300" />
        <br /><strong>Description</strong>
      </td>
    </tr>
  </table>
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
