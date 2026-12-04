# PCB Design – Guitar Key Detection System

## Overview

This directory contains the PCB design files for the Guitar Key Detection System. The printed circuit board (PCB) is the next stage in the hardware development process, transitioning the analog circuit design from individual components and breadboard connections into a more organized and reproducible hardware implementation.

The PCB was designed using **Altium Designer**, with the goal of integrating the analog signal-conditioning circuitry and its associated connections onto a dedicated board.

Rather than relying on loose wiring between components, a PCB uses copper traces to establish electrical connections between component pads, creating a more structured hardware implementation.

## Design Objectives

The main objectives of the PCB design are to:

- Translate the developed circuit schematic into a physical PCB layout.
- Establish appropriate component footprints and placements.
- Route electrical connections using copper traces.
- Organize the analog signal-conditioning circuitry and its connections.
- Provide accessible connection points for external components and the embedded system.
- Allow for future testing, modification, and hardware integration.

## Circuit Integration

The PCB is intended to support the analog guitar signal-conditioning circuit developed in the `Hardware/` directory.

The analog signal path consists of the following stages:

1. **Audio Input:** Receives the electrical audio signal from the electric guitar through a ¼-inch input jack.
2. **AC Coupling and DC Biasing:** Uses capacitors and a resistor voltage divider to establish a suitable DC operating point for the incoming AC signal.
3. **Signal Amplification:** Uses an operational amplifier configured as a non-inverting amplifier to increase the AC signal amplitude.
4. **Low-Pass Filtering:** Uses an RC filter to attenuate higher-frequency components before analog-to-digital conversion.
5. **Analog-to-Digital Conversion:** Interfaces the conditioned signal with an external ADC through its analog input channel.
6. **Embedded System Interface:** Provides the connections required to communicate with the embedded processor.

The PCB layout is intended to bring these stages together while maintaining clear connections between the analog input, signal-conditioning circuitry, power supply, ground, and external interfaces.

## PCB Design Process

The PCB was developed using Altium Designer. The general design process involved the following stages.

### 1. Schematic Development

The circuit schematic defines the electrical connections between components. Component values, power connections, signal paths, and other electrical relationships are established before transferring the design into the PCB layout.

### 2. Component Footprints

Each schematic component requires a corresponding PCB footprint. A footprint defines the physical arrangement of pads and dimensions needed to mount or solder the component onto the board.

Selecting appropriate footprints is important to ensure that the physical PCB matches the components intended for assembly.

### 3. Component Placement

Components are arranged on the PCB according to their electrical connections, physical dimensions, and functional roles.

Placement is particularly important for analog circuits because unnecessary trace lengths and poor layout choices can introduce unwanted noise or interfere with signal integrity.

### 4. PCB Routing

Copper traces are used to connect component pads according to the schematic.

The routing process involves establishing electrical connections while considering trace widths, clearances, power distribution, grounding, and the physical organization of the board.

### 5. Design Verification

Before manufacturing, the PCB layout should be checked against the schematic to identify missing connections, incorrect footprints, clearance violations, and other design issues.

Altium's Electrical Rules Check (ERC) and Design Rule Check (DRC) help identify potential problems before the board is fabricated.

## Design Considerations

Several considerations are important when developing a PCB for an analog signal-processing application.

### Analog Signal Integrity

The guitar input is a relatively small analog signal, making the layout of the input and amplification stages important. Signal traces should be kept appropriately organized, with unnecessary routing lengths avoided where practical.

### Power and Grounding

The board requires suitable power connections and a common ground reference for its components and external interfaces.

Decoupling capacitors should be positioned close to the relevant IC power pins to help reduce supply noise.

### Component Accessibility

External connections and components should be positioned so that the board can be assembled, tested, and interfaced with other hardware.

### Future Modifications

The layout is intended to support future hardware development and integration. Where appropriate, additional connection points and optional component paths can make it easier to experiment with different configurations without redesigning the entire board.

## Optional Low-Pass Filter Adjustment

The analog input design includes an RC low-pass filter consisting of a 220 Ω resistor and a 100 nF capacitor.

The cutoff frequency of this filter is determined by:

$$
f_c = \frac{1}{2\pi RC}
$$

Using the selected component values:

$$
f_c = \frac{1}{2\pi(220)(100\times10^{-9})}
$$

$$
f_c \approx 7.23\text{ kHz}
$$

An optional potentiometer connection is being considered in parallel with the 220 Ω resistor path to allow experimentation with the filter resistance and cutoff frequency.

This is an optional design feature rather than a required part of the circuit. The default resistor path can remain in use when the potentiometer is not installed. The final implementation and resulting resistance range should be verified against the completed schematic.

## PCB Layout and Visual Documentation

The following images will document the PCB design and its development in Altium Designer.

### 2D PCB Layout

<img width="847" height="343" alt="image" src="https://github.com/user-attachments/assets/5d6282de-808e-41b8-b37f-cdd78a921096" />


*Figure 1. Two-dimensional PCB layout showing component placement and copper routing.*

### 3D PCB View

<img width="846" height="356" alt="image" src="https://github.com/user-attachments/assets/c0234c3c-5074-4870-9b08-5a8dbcb08efa" />

*Figure 2. Three-dimensional representation of the PCB in Altium Designer.*

### Schematic
<img width="550" height="370" alt="image" src="https://github.com/user-attachments/assets/4712c3a7-3bd7-4490-b505-cf2d98d4e8ba" />

<img width="660" height="330" alt="image" src="https://github.com/user-attachments/assets/0d29c1ef-30cf-4477-96dc-235b5d3185aa" />

*Figure 3 & 4. While in a rush to make the PCB, the schematic and design definitely need work, but using KiCad I made another schematic that essentially sums up all the work 

## Future Development

The next stages of PCB development include:

- Completing and verifying the PCB layout.
- Reviewing component footprints, trace routing, and board clearances.
- Performing electrical and design rule checks.
- Generating manufacturing outputs.
- Fabricating and assembling the PCB.
- Testing the assembled board and verifying its operation with the analog input circuit and embedded system.

# Currently made the Gerber file and sent it to JLCPCB

## Conclusion

The PCB represents the transition from circuit-level design to a physical hardware implementation. By transferring the analog signal-conditioning circuit into Altium Designer, the project moves toward a more organized, reproducible, and practical hardware platform.

The design also provides an opportunity to consider aspects of hardware development beyond the circuit schematic, including component footprints, physical placement, routing, grounding, signal integrity, and manufacturability.

Ultimately, the PCB is intended to provide a foundation for integrating the analog guitar input circuitry with the embedded system and its digital signal-processing software.
