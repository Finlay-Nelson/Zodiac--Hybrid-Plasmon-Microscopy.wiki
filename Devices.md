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

## <img src="https://github.com/user-attachments/assets/38448344-60a4-4b95-bca2-409b67a7de6a" alt="Logo" width="20" /> Zaber Stepper Motor XY-Stage

The ASR100B120B-T3A is a dual-axis linear motorised stage controller with 100mm and 120mm translation along its lower and upper axis respectively. The position of a sample mounted within the stage insert is controlled along these axes by rotation of the appropriate lead screw. This can be mediated through supply of a designated end point, or continuous translation until user interruption; whether manually or through software control. With one full rotation of the lead screw equating to 2mm translation, 200 motor steps per revolution, and a microstep resolution of 1/64th of a motor step, the smallest achievable translation of the stage is 0.156um. The stage is also fitted with adjustable magnetic limit switches that enable restricted travel as necessary. The controller's AutoDetect feature ensures that the appropriate settings are configured according to the type of peripheral connected. The A-MCB2 allows manual control of stage position, as well as use of the Zaber Launcher program or custom applications through the zaber_motion library.

<div align="center">
  <table>
    <tr>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/e1613c55-ace1-4167-9670-4bc592b5863d" alt="Zaber ASR100B120B-T3A Motorised Stage" width="200" />
        <br /><strong>Zaber ASR100B120B-T3A Motorised Stage</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/4bb57dcd-8dbb-4c4c-b61e-1b6cefa9378b" alt="Zaber ASR100 Universal Insert" width="200" />
        <br /><strong>Zaber ASR100 Universal Insert</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/e885410a-4ff1-407e-9af5-4639d06e5eee" alt="Zaber A-MCB2 Controller" width="200" />
        <br /><strong>Zaber A-MCB2 Controller</strong>
      </td>
    </tr>
  </table>
</div>

## <img src="https://github.com/user-attachments/assets/464928a2-448d-4b4a-806f-b60ce4a23362" alt="Logo" width="30" /> Physike Instrumente Piezoelectric Z-Stage

The Q-545.140 Q-Motion Precision Linear Stage is a small footprint piezoelectric stage, adpated to hold a microscope objective lens. Through noncontact optical linear encoding and a modified sawtooth voltage supplied by the driver electronics, the stage achieves a measurement resolution of 1nm to compliment its 6nm incremental step size. An applied voltage from the controller deforms the piezoelectric material which gives rise to the stage actuation. This model has a travel range of 13mm and is capable of speeds of up to 8mm/s  While manual control peripherals to control this device are available, strictly software control is opted for within the Scimitar configuration due to the delicate nature of the associated components and the likelihood of damage. This can be through either the PI Mikromove package or the pipython library

<div align="center">
  <table>
    <tr>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/f31f228f-9346-4b89-b86c-288a52f6ddc8" alt="PI Q-545.140 Q-Motion" width="200" />
        <br /><strong>Q-545.140 Q-Motion</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/1a6cf84e-74e5-41b9-aa7c-da4c287abf1a" alt="PI E-873 Controller" width="200" />
        <br /><strong>E-873 Controller</strong>
      </td>
    </tr>
  </table>
</div>

## <img src="https://github.com/user-attachments/assets/5e2f5170-41b8-4164-9ba7-e68d53e8a44a" alt="Logo" width="60" /> Vortran Stradus 660 Laser Diode

This direct diode, TEM00 laser offers high optical power and lowest noise, benefiting from the sealed optics module that ensures long term power stability and longer life diode operation; short term power stability is enhanced through an external photo-detector protected from the outside environment inside the sealed module, while long term power stability is enhanced due to isolation from contaminants generated from the electronics. The diode is operated with a 12V DC supply to the miniature D-connector at the rear of the laser head. The power output of the diode is limited to 100mW and is useable in continuous wave, digital modulation (toggle between 0mW and the specified output according to a TTL trigger), and analogue control (output scaled to the voltage supplied) modes. A remote control box allows a keyed lock switch and interlock connections, as well as an external emission LED indicator. PC connection via USB or RS-232 (on the remote control box) allows interfacing with the diode through the Versalase package or custom software built upon the serial connection.

<div align="center">
  <table>
    <tr>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/efee918f-55f6-470e-b468-0f5fb95897d2" alt="Vortran Stradus 660" width="200" />
        <br /><strong>Vortran Stradus 660</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/57df4fdd-a5b0-4fae-9751-57520412ea25" alt="Vortran Remote Control Box" width="200" />
        <br /><strong>Vortran Remote Control Box</strong>
      </td>
    </tr>
  </table>
</div>

## <img src="https://github.com/user-attachments/assets/09b39382-27e1-4eb8-9128-f240b9ba854f" alt="Logo" width="30" /> National Instruments USB6349 DAQ

![image](https://github.com/user-attachments/assets/f7864876-2027-48a5-9c65-5740292a925a)

## <img src="https://github.com/user-attachments/assets/cef5ff80-5270-4c9c-8330-9013510a52d6" alt="Logo" width="80" /> Thorlabs CCS200 Spectrometer

![image](https://github.com/user-attachments/assets/c292d367-0528-45ab-a930-1207cabe9bb6)




## DAQ Devices - Digital Output

The NI USB6349 DAQ is capable of supporting up to 8 digital outputs at any given time. The current list of devices connected to these outputs is:
* PO0: Thorlabs SLS205 - TTL triggers toggle shutter activation (0V shutter open / 5V shutter closed
* PO1: Agilent 33220A - Toggle the output state of a pre-ordained function from the 33220A configuration scripts; requires a voltage-gated burst signal
* PO2: Vortran Stradus 600 - Switch between 0 and a specified optical output power when set to digital modulation
* PO3: Thorlabs CCS200 - Begin acquiring spectra according to the specifications outlined in the CCS200 configuration scripts

<div align="center">
  <table>
    <tr>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/43048d10-95ac-4204-8de3-7b544847b392" alt="Thorlabs SLS205" width="200" />
        <br /><strong>PO0: Thorlabs SLS205 Shutter</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/ae81b367-8f38-4c30-b74c-b2d193fd9c6e" alt="Agilent 33220A" width="200" />
        <br /><strong>PO1: Agilent 33220A Output</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/efee918f-55f6-470e-b468-0f5fb95897d2" alt="Vortran Stradus 660" width="200" />
        <br /><strong>PO2: Vortran Stradus 660 Digital Modulation</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/c292d367-0528-45ab-a930-1207cabe9bb6" alt="Thorlabs CCS200" width="200" />
        <br /><strong>PO3: Thorlabs CCS200 Spectrum Acquisition</strong>
      </td>
    </tr>
  </table>
</div>
<div align="center">
  <table>
    <tr>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/43048d10-95ac-4204-8de3-7b544847b392" alt="Thorlabs SLS205" width="200" />
        <br /><strong>PO0: Thorlabs SLS205 Shutter</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/ae81b367-8f38-4c30-b74c-b2d193fd9c6e" alt="Agilent 33220A" width="200" />
        <br /><strong>PO1: Agilent 33220A Output</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/efee918f-55f6-470e-b468-0f5fb95897d2" alt="Vortran Stradus 660" width="200" />
        <br /><strong>PO2: Vortran Stradus 660 Digital Modulation</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/c292d367-0528-45ab-a930-1207cabe9bb6" alt="Thorlabs CCS200" width="200" />
        <br /><strong>PO3: Thorlabs CCS200 Spectrum Acquisition</strong>
      </td>
    </tr>
  </table>
</div>

## DAQ Devices - Analogue Input
* AI0: Thorlabs PDA100A2 (Transmission)
* AI1: Thorlabs PDA100A2 (Reflection)
* AI2: Thorlabs SLS205 (Internal Power Meter)
* AI3: Agilent 33220A (Signal Output)

<div align="center">
  <table>
    <tr>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/a2d30e4a-7257-4197-bd47-7433c5a6a130" alt="Thorlabs PDA100A2" width="200" />
        <br /><strong>AI0: Thorlabs PDA100A2 (Transmission)</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/a2d30e4a-7257-4197-bd47-7433c5a6a130" alt="Thorlabs PDA100A2" width="200" />
        <br /><strong>AO1: Thorlabs PDA100A2 (Reflection)</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/43048d10-95ac-4204-8de3-7b544847b392" alt="Thorlabs SLS205" width="200" />
        <br /><strong>AO2: Thorlabs SLS205 Internal Power Meter</strong>
      </td>
      <td align="center" valign="bottom">
        <img src="https://github.com/user-attachments/assets/ae81b367-8f38-4c30-b74c-b2d193fd9c6e" alt="Agilent 33220A" width="200" />
        <br /><strong>AO3: Agilent 33220A Output</strong>
      </td>
    </tr>
  </table>
</div>
