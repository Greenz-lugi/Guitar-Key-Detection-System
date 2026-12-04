 # Real-Time Guitar Audio Processing System

## Project Team

| Jamal Antabeel | Joaquin Plaza Herrera | Dhared Aldrich Drew | Avgusta Gasenko |
|:---:|:---:|:---:|:---:|

---

## Overview

We are developing a guitar key detection system that identifies musical notes and chords played on an electric guitar.

The system uses an analog front-end circuit to condition the guitar signal before converting it into digital samples using an **MCP3208 12-bit ADC**. A **BeagleY-AI** then processes the sampled signal using C/C++ to analyze its frequency content and identify musical chords.

The goal is to develop a system capable of recognizing multiple guitar chords in real time, combining analog electronics, digital signal processing, and embedded software.

## System Architecture

The project is divided into three main stages:

### 1. Analog Signal Conditioning

- AC coupling and DC biasing.
- Signal amplification using an MCP6002 operational amplifier.
- Low-pass filtering to reduce unwanted high-frequency components before sampling.

### 2. Analog-to-Digital Conversion

- MCP3208 12-bit ADC.
- SPI communication between the ADC and BeagleY-AI.
- Guitar signal sampled through ADC channel 0.

### 3. Digital Signal Processing

- C/C++ software running on the BeagleY-AI.
- Analysis of sampled guitar signals.
- Identification of musical notes and chords.

## Project Development & Demonstrations

The project has evolved from an initial guitar audio-processing prototype into a working system that combines real-time musical input detection, a website interface, and guitar-controlled gaming.

### Real-Time Guitar Key Detection

The initial software implementation successfully captured guitar audio and identified several musical chords, including:

- A minor (Am)
- B minor (Bm)
- C major (C)
- G major (G)
- D major (D)
- E major (E)

This established the foundation for the project, demonstrating that guitar audio could be processed and analyzed to recognize musical information in real time.

### Website Integration

The next stage connected the guitar detection software to a website interface.

This provided a visual way to interact with the system and observe its output, moving beyond terminal-based operation. The software and website were successfully demonstrated together, establishing a working connection between the audio-processing system and a graphical user interface.

### Guitar-Controlled Gaming

The latest software implementation expanded on the website functionality by introducing keyboard emulation through guitar inputs.

Detected guitar inputs were assigned to keyboard controls, allowing the guitar to function as an alternative input device for video games.

For the demonstration, six open guitar strings were used as inputs. This was intentional, as the professor participating in the demonstration did not have prior guitar experience. Using open strings made the system easier to learn and demonstrate.

The six inputs were mapped to the following keyboard controls:

| Guitar Input | Keyboard Control |
|---|---|
| Input 1 | W |
| Input 2 | A |
| Input 3 | S |
| Input 4 | D |
| Input 5 | Space |
| Input 6 | F |

The system was demonstrated using **Super Mario**, with the professor controlling the game through the guitar.

An important feature of this implementation is that the input-to-keyboard mappings are customizable. Users can assign different guitar inputs to whichever keyboard controls they want, depending on the application or their learning objectives.

This introduces a potential educational application for the project: learning guitar through video games. Instead of practising chords in isolation, users could assign specific chords to game controls and practise the ones they want to improve while playing.

The website functionality is also retained, allowing the system to provide a visual interface alongside its gaming capabilities.

### Hardware Development

Alongside the software, the project has explored multiple analog front-end designs for conditioning the guitar signal before it reaches the ADC.

The current direction is to combine the strongest aspects of the hardware designs developed by Jamal and Dhared into a more complete and refined implementation.

Further hardware development includes PCB design, with the longer-term goal of producing a compact and reliable circuit suitable for integration into a physical enclosure.

### Future Improvements

Although the main functionality has been demonstrated, there are still areas that could be improved.

On the software side, further work could focus on reducing latency, improving chord recognition stability, and preventing previously detected inputs from being repeated when a new signal is being played.

On the hardware side, future work could include PCB fabrication, a 3D-printed enclosure for the electronics, and further refinement of the analog signal-conditioning circuitry.

Ultimately, the goal is to develop a reliable and scalable system while exploring applications that combine embedded systems, music, and human-computer interaction.

## Development Demonstrations

The following video documents the initial working implementation of the guitar key detection system:

[Guitar Key Detection System – Initial Working Demonstration](https://drive.google.com/file/d/1wev5ISjBDpGWXXvGDHWWp2vrMQXHoieD/view?usp=sharing)





