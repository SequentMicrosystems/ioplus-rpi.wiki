## General Description

![2023-12-04_19-04](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/6866bbf6-500e-4c1a-9d66-31d746c5b1f2)

The Home Automation Card is a stackable expansion card for Raspberry Pi. The card is compatible with
all Raspberry Pi versions from Zero to 5. It provides the ideal solution for your Raspberry Pi Home
Automation projects. Read temperatures in up to 8 zones with analog inputs. Control your heating and
cooling system with the 8 onboard relays. Add another 8-RELAYS to control your sprinklers, or 4-
RELAYS to control high voltage appliances. Use the 8 optically isolated digital inputs for your security
system. Activate the hardware watchdog to monitor and power cycle the Raspberry Pi in case of
software lockup. Control four-light systems with the four PWM open-drain outputs (you supply external
power up to 24V). Control four light dimmers using 0-10V outputs.


## Features

- Eight relays with status LEDs and pluggable connectors
- Eight layer stackable
- Eight 12-bit A/D inputs
- Four 13-bit DAC outputs (0-10V dimmers)
- Four PWM 24V/4A open-drain outputs with settable frequency and number of pulses.
- Eight optically isolated digital inputs
- Contact closure/Event counters up to 100 Hz
- Four Quadrature Encoder inputs
- 26 GPIOs (26 GPIOs from Raspberry Pi)
- One Wire Bus for connecting with 18B20 temperature sensor.
- Pluggable Connectors 26-16 AWG for all ports
- On-board hardware watchdog
- On-board resettable fuse
- Reverse power supply protection
- 32-bit Processor running at 48MHz
- Command line
- Python Library
- Node-Red Nodes
- Domoticz Plugin
- OpenPLC example integration
- Firmware Update
- All mounting hardware included: brass stand-offs, screws and nuts
- Hardware self-test with loop-back cable
- Open source hardware and schematics

Up to eight Home Automation Cards can be stacked on top of one Raspberry Pi. Each card is equipped
with a 32-bit STM processor running at 48MHz. The Home Automation Cards share a serial I2C bus using
only two of the Raspberry Pi’s GPIO pins to manage all eight cards. This feature leaves the remaining 24
GPIOs available for the user.

The DAC outputs can be used to control 0-10V dimmers, using the on-board 12V power supply.

The Open Drain Outputs can be used to control analog or digital loads up to 24V and 4A.The ports are not equiped with protection diode so, you need to use one if you drive inductive loads.


## What's in Your Kit

1. Home Automation Card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/75701dbe-ae37-44a2-b439-98b3927d7df1)

2. Brass standoffs, screws and nuts
    - Four M2.5x18mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/a50452d1-4e94-4886-b022-2c2095244daf)

3. Connector plugs
    - Nine 5-pin 3.5mm pitch connector plugs for relays and I/O's
    - One 2-pin 3.5mm pitch connector plug for power

![image](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/d46f4c6c-4edf-463a-8796-c15cc98eb048)

## Quick Start-up Guide

1. Plug your Home Automation Card on top of your Raspberry Pi and power up the system.
2. Enable I2C communication on Raspberry Pi using raspi-config.
3. Install the software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/ioplus-rpi.git
cd ~/ioplus-rpi
sudo make install
```
4. Run the software:
```bash
ioplus
```
The program will respond with a list of available commands.


## Board Pinout

![image](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/5b8b05f9-dd45-44b5-a37e-354a889b33a7)

![image](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/8adee49a-1077-4cf9-9e51-fb57d549e41f)

![image](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/337d5417-8c03-4bd8-be54-16d22e4cf327)


Your Home Automation Card comes with appropriate mounting hardware. Up to eight Home
Automation Cards can be stacked on top of one Raspberry Pi.

Eight LEDs (LED R1-R8) indicate the status of their respective relay. An LED is lit when the corresponding
relay is energized.

## Stack Level Jumpers

The Home Automation Card is controlled by Raspberry Pi using only the I2C interface. It occupies the
address space 0x28 - 0x2F. The local address can be configured using the Stack Level Jumpers. Two
jumpers are provided for your convenience. A maximum stack of eight cards require a total of 12
jumpers.

Up to eight Home Automation Cards may be stacked on your Raspberry Pi module. Cards can be
installed on Raspberry Pi in any order. The 3 position jumper installed in the middle of the card selects
the stack level, as shown below:

![2023-12-04_19-30](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/4529e57a-bd2b-41ff-b40d-02e5c57c24e1)


## Power Requirements

The Home Automation Card requires +5V power, supplied either from the Raspberry Pi expansion bus,
or from its own power connector. The on-board relays are powered by the +5V. A local 3.3V regulator
powers the rest of the circuits (see Schematics).

**Raspberry Pi** current consumption:
- **250 mA** @ **+5V** (could be as high as 2A)

**Home Automation** current consumption:
- **50 mA** @ **+5V** (all relays **OFF**)
- **750 mA** @ **+5V** (all relays **ON**)

The power connector can handle up to 8A and is protected by a 3A resettable fuse We recommend
using a 5V regulated power supply rated at 4A or higher. The power connector has reverse polarity
protection. If you apply the power incorrectly the board will not be damaged but will not work.
The Home Automation Card can be stacked up to eight levels. A multi-stack configuration can be
powered from any of the cards. An eight stack needs 400 mA for electronic circuits, leaving 2.5A for
relays. With some margin of error, not more than 24 relays can be ON at the same time.

If your application requires more relays to be ON at the same time, we recommend using a power
supply rated 5A or higher, with a split cable to power multiple cards.


## Hardware Watchdog

The Home Automation Card contains a built-in hardware watchdog which will guarantee that your
mission-critical project will recover and continue running even if Raspberry Pi software hangs up. After
power up the watchdog is disabled, and becomes active after it receives the first reset.

The default timeout is 120 seconds. Once activated, if it does not receive a subsequent reset from
Raspberry Pi within 2 minutes, the watchdog cuts the power and restores it after 10 seconds.

Raspberry Pi needs to issue a reset command on the I2C port before the timer on the watchdog expires.
The timer period after power up and the active timer period can be set from the command line. All the
watchdog commands are described by the online help function.


## Communication Ports

The Home Automation Card has an RS485 Port connected to the Raspberry Pi Serial Port #1 (RS485Tx to
GPIO pin 8, RS485Rx to GPIO pin 10) and a 1-Wire interface driven by the local processor.

![image](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/dc28d441-b902-4671-8753-91b12a49d584)


## Normal-open Relays

Eight on-board relays are wired in groups of four to two connectors. Each connector has one common
port and four normal-open relay contacts. Due to the trace width and gap limitations, relay contacts are
limited to 24VAC/DC and maximum 4A. The current limit is the sum of all loads for each 4-relay
connector. Thus, the board can drive one 4A load, two 2A loads or four 1A loads.

![2023-12-04_19-37](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/dfe3229d-02e4-4c53-80c1-eb8a1781a54e)

>> Relays 1-4 configuration

![2023-12-04_19-38](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/10a5d077-28d5-4e6b-a690-1d6495a557dc)

>> Relays 5-8 configuration

## Optically Isolated Inputs

The optical inputs have 1K series resistor connected to the 5V power supply. Inputs can be used to sense
a contact closure, an open collector/open drain circuit or a quadrature encoder.

![2023-12-04_19-38_1](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/e2bfc8d6-e0cb-4642-a9ff-cf3eba2ab2d5)

>> Contact Closure Configuration

![2023-12-04_19-39](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/769678a7-cf35-4373-a7f0-083cd9c82fbc)

>> Open-Drain/Open-Collector Configuration

The Home Automation board can count contact closure signals on the rising or falling edge of the signal,
up to 100 Hz.

![2023-12-04_19-39_1](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/827b7fb3-75ca-4137-abcf-3fd8e5144c12)

>> Quadrature Encoder Configuration


## 0-3.3V Analog Inputs

The Home Automation Card can measure eight analog input signals from 0 to 3.3V.

![2023-12-04_19-40](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/3d7e8916-d860-46cd-872d-458c8004ed45)

>> Analog Inputs Configuration

![2023-12-04_19-41](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/bec6cc09-40c0-48a3-982f-4cf5a44f7c98)

>> Temperature Measurement Configuration (4 of 8 channels)

The analog inputs can be used to measure temperatures using external thermistors. The recommended
thermistor value is 10Kohms.


### Temperature Measurement Using Lower Resistance Thermistors

You can use lower value thermistors by installing an additional pull-up resistor in parallel with the on-
board 15Kohms. Each input has an 0805 uninstalled resistor for this purpose, as shown in the picture
bellow.

![2023-12-04_19-42](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/1e3024ef-8e3a-4693-b323-cd4541d31cb7)

When reading analog signals, the Home Automation board responds with the signal value, in volts. You
will have to compute the corresponding temperature using the table provided by the thermistor
manufacturer.

### Example

To use 1Kohm thermistor, install 2Kohm 0805 resistors on the desired channels. The pull-up resistor will
be 2Kohms in parallel with 15Kohms, or 1.76Kohms. At ambient temperature, the voltage reading will be
approximately half scale.


## 0-10V Outputs/Light Dimmers

There are two accepted standards for 0-10V dimmers: the IEC standard for current sink controls, 60929
Annex E, and the ESTA E1.3 standard for current source controls. Both standards call for a maximum
current of 2mA per channel. The Home Automation Card has an on-board 12V power supply and
supports both standards.

The Home Automation Card can supply up to 10mA on each of the four DAC outputs. Thus, you can
connect up to five Dimmer Controllers on each channel, for a total of 20 dimmable lights.

![2023-12-04_19-44](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/57ed4c53-b454-44c1-a8eb-a98c698e7eea)

> Light Dimmers Configuration

The Home Automation Card can control any four industrial control devices which requires 0-10V and
less than 10mA per channel.


## Open Drain Outputs With PWM

Use this configuration to power loads up to 4A. You must provide the external power supply of up to
24V. You can use the command system to turn the outputs on and off, or proportional control using
PWM. The PWM frequency is 48KHz and the fill factor can be controlled from 0% to 100%. The power
supply must be able to provide the current required by the sum of the four loads.

![2023-12-04_19-44_1](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/73eb4c92-dba7-425c-a9bf-08434b65b3d8)

>> Open Drain Outputs Configuration


## Specifications

**On board resettable fuse**: 3A

**Open Drain Outputs**:
- Maximum output current: 4A
- Maximum output voltage: 24V
- PWM frequency: 48KHz

**Analog Inputs**:
- Maximum input voltage: 3.3V
- Input Impedance: 50 KΩ
- Resolution: 12 bits
- Sample rate: 250 samples/sec.

**Gpio Lines**:
- Directly from the on-board STM32F030 microprocessor under control of the software

**Dac Outputs**:
- Resistive load: Minimum 1 KΩ
- Accuracy: ±1%

**Opto-Isolated Inputs**:
- Pull-up Resistor: 1K @ 5V
- Isolation Resistance: Minimum 10<sup>12</sup> Ω

**Relay Outputs**:
- Maximum current/voltage: 5A/48V

**Power Consumption**:
- 50 mA @ +5V (all relays OFF)
- 750 mA @ +5V (all relays ON)

For details on connecting to the various inputs and outputs of the Home Automation the user should
refer to the schematics provided here and to the data sheets for the device implementing specific the
input or output (e.g. for the Opto-Isolated Inputs one would refer to the TLP-29104 data sheet.) It is the
user’s responsibility to maintain input and output voltages and currents within the range specified by
the manufacturer’s documentation.


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/7302fc35-aba5-478a-b118-fdd1aa2ef5de)

Home Automation and its compatible add-on cards can be mounted in any order. You may also intermix
cards from other vendors, assuming they do not use the same I2C address (see STACK LEVEL JUMPERS
section on page 6). It is recommended that you power the Raspberry Pi and the Home Automation Cards
from the same supply, and that the Home Automation Card being powered is the card nearest the
Raspberry Pi.


## Software Setup

1. Have your Raspberry Pi ready with the latest OS.

2. Enable I2C communication:

```bash
sudo raspi-config
```

![2023-12-04_19-56](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/9d883c0b-9eb9-4902-ad96-d86923c84aef)

![2023-12-04_19-57](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/b8744097-1821-44a4-ba3f-3cfb5255c7c2)

![2023-12-04_19-58](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/49451b08-fef6-4bb4-95df-2ae1f0ce5b5c)

2. Install the Home Automation software from github.com:

```bash
cd
git clone https://github.com/SequentMicrosystems/ioplus-rpi.git
cd ioplus-rpi
sudo make install
```

3. Run the software:
```bash
ioplus
```

> The program will respond with a list of available commands.

- After installing the software, you can update it to the latest version with the commands:

```bash
cd ~/ioplus-rpi
git pull
sudo make install
```

## Analog Inputs/Outputs Calibration

All the analog inputs and outputs are calibrated at the factory within ±1%, but firmware commands
permit you to re-calibrate the board, or to calibrate it to better match your requirements. Each input is
calibrated at two points and the internal software interpolates the voltage linearly between these two
points. Calibration data is stored in on-board Flash ROM. For the best accuracy you should select one
point close to the low end of the range of expected inputs or output and the other at the high end of the
range.

To calibrate the inputs, the user must provide and accurate DC voltage. (Example: to calibrate 0-3.3V
inputs, the user must provide an adjustable power supply). To calibrate the outputs, the user must issue
a command to set the output to a desired value, measure the result and issue the calibration command
to store the value.

The values are stored in flash and the input curve is assumed to be linear. If a mistake is made during
calibration by typing the wrong command, a RESET command can be used to reset all the channels in the
corresponding group to factory values. After RESET calibration can be restarted.

The board can be calibrated without an external voltage reference, by first calibrating the outputs and
then routing the calibrated outputs to corresponding inputs.

### Analog Inputs Calibration

1. Apply 0.1V to analog input

2. Calibrate analog input' low limit:

```bash
ioplus <stack> cuin <channel> 0.1
```

3. Apply 3.2V to analog input

4. Calibrate analog input's high limit

```bash
ioplus <stack> cuin <channel> 3.2
```

### Reset calibration of analog input:

```bash
ioplus <stack> rcuin
```

### 0-10V Outputs Calibration

1. Set 0-10V output to low limit:

```bash
ioplus <stack> uout <channel> 0.5
```

2. Calibrate 0-10V output's low limit:

```bash
ioplus <stack> cuout <channel> <actual_value>
```

3. Set 0-10V output to high limit:

```bash
ioplus <stack> uout <channel> 9.5
```

4. Calibrate 0-10V output's high limit:

```bash
ioplus <stack> cuout <channel> <actual_value>
```

### Reset calibration of 0-10V outputs:

```bash
ioplus <stack> rcuout
```

## Home Automation Card Self Test

The firmware has two commands for self testing the card. Perform these tests only after power up, with
all I/O connectors removed.

### Self testing relays

Run the command:

```bash
ioplus <stack> reltest
```

The card will turn all the relays on, in numerical order, at 150mS interval, and then will turn them off
with the same frequency. The command runs until you stop it from the keyboard. You can hear the
relays closures and can watch the corresponding LED's lighting.

### Self testing with the loopback cable

All inputs, outputs and relay contacts can be tested using a 3 connector loopback cable as shown below.
You can buy the cable from us, or make it yourself using 3 of the 9 connector plugs provided (assuming
you do not need all of them for inputs and outputs)

![2023-12-04_19-51](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/bc4118a8-e01d-4298-b960-8ed6d1c2c5d5)

Insert the loopback card into the IO Connector of the Home Automation Card and run the command:
```ioplus <stack> iotest <test>```

The optional <test> parameter indicates the number of the test to be run. If not specified, the software
tries to find the cable and perform the required test. The parameter can have the values 1, 2 or 3.

TEST 1: Self test the GPIOs and Opto-isolated Inputs 1-4 using Relays 1-4. Insert the cable as shown.
Connectors can be plugged into the Home Automation Card in any order. Run the command:
```ioplus <stack> iotest 1```

![2023-12-04_19-54](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/d3145fe2-8a29-423d-8942-b5c44a6e7374)

TEST 2: Self test the Analog Inputs using the Analog Outputs. Insert the cable as shown. Again,
connectors can be plugged in any order. Run the command:
```ioplus <stack> iotest 2```

![2023-12-04_19-54_1](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/e2346ed5-4507-4b45-bd8e-774ae8c20fcd)

TEST 3: Self test the Open Drain outputs and Opto-Inputs 5-8 using Relays 5-8. Insert the cable as shown
in any order and run the command:
```ioplus <stack> iotest 3```

![2023-12-04_19-55](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/e426421d-bb3e-4d2b-81b8-a0711fea2a34)