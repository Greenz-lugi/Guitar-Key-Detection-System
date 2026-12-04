# Software

This directory contains the software components of the Guitar Key Detection System repository. It currently includes two independent projects involving audio processing, signal analysis, and note detection.

## Projects

### Vocal Note Detection using Computer Vision
**Directory:** `Vocal-Note-Detection-CV/`

A project exploring vocal note detection through audio processing and computer vision. The system uses a camera to detect a person's face while they sing, with the goal of identifying the musical notes being produced.

This was our initial approach at a higher abstraction level, whereas in embedded systems we work a bit more on the lower abstraction, dealing with the analog circuit which the other code introduces/works on. Both projects need more work and updates, however just putting it here to show our progress.

https://github.com/user-attachments/assets/01a16f5d-ef7f-4e2e-895d-b1913a67f139


###  Guitar Key Detection
**Directory:** `Guitar-Key-Detection/`

A project focused on detecting musical notes and chords played on an electric guitar. It processes guitar audio signals using digital signal processing techniques, including Fast Fourier Transform (FFT) analysis, to identify the notes and determine the musical key.

[Guitar Key Detection System (Officially Working)](https://drive.google.com/file/d/1wev5ISjBDpGWXXvGDHWWp2vrMQXHoieD/view?usp=sharing)

### Website-Based Guitar Key Detection Demo

The initial working implementation successfully resolved the issues encountered during development and connected the guitar key detection software to a website interface.

The website provided a visual way to interact with the system and observe the detected musical information. This demonstrated how the signal-processing software could be integrated with a graphical interface rather than operating exclusively through the terminal.

### Guitar-Controlled Gaming

The final implementation expanded on the website-based functionality by introducing keyboard emulation through guitar chord detection.

Instead of simply identifying chords, the system maps detected guitar chords to keyboard inputs. This allows the guitar to act as an alternative input device for playing video games and interacting with other applications.

For the demonstration, six open guitar strings were used to establish the chord mappings. This was intentional, as the professor playing the demonstration did not have prior guitar experience. Using open strings made the system easier to learn and demonstrate.

The implemented keyboard mappings were:

| Guitar Chord | Keyboard Input |
|---|---|
| Chord 1 | W |
| Chord 2 | A |
| Chord 3 | S |
| Chord 4 | D |
| Chord 5 | Space |
| Chord 6 | F |

The system was demonstrated using **Super Mario**, with the professor controlling the game by playing the corresponding guitar chords.

An important feature of this implementation is that the chord-to-keyboard mappings can be customized. Different chords can be assigned to different keyboard inputs depending on the application or the user's learning objectives.

This also introduces a potential educational application: users could practise specific guitar chords by assigning them to controls in a video game. Rather than following a fixed set of chords, the mappings could be adjusted to target whichever chords a player wants to improve.

The goal is to combine guitar practice with interactive gameplay, making the learning process more engaging while demonstrating how audio processing can be used as an alternative human-computer interface.

## External Libraries

### KissFFT
- **Purpose:** Fast Fourier Transform (FFT) processing.
- **Repository:** https://github.com/mborgerding/kissfft
- **License:** BSD-3-Clause
- **Author:** Mark Borgerding

KissFFT is an external library used for frequency-domain analysis. It is maintained separately from the project's original source code.
