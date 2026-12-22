# Voice Command Recognition System (Edge AI – TinyML)

Design and development of a real-time keyword spotting / voice command recognition system on an embedded microcontroller, created as a laboratory exercise combining signal acquisition, DSP, serial communication, and TinyML.

## Overview

- **Topic:** Artificial Intelligence in Embedded Systems (Edge AI – TinyML), Digital Signal Processing (DSP)
- **Platform:** `NtuaBoard_G2` featuring the **ARM Cortex-M4 STM32G473RET6** microcontroller
- **Objective:** Capture analog audio at 16 kHz, extract spectral features in real time over a ~1 s sliding window, and classify a limited set of spoken commands (e.g., `yes`, `stop`, `left`, `right`) while ignoring unknown words.

## Key Features

- **16 kHz Audio Sampling:** Timer-triggered ADC conversions transferred to a circular buffer via DMA to keep the CPU free for signal processing.
- **Real-Time Feature Extraction:** On-device computation of spectral features (FFT, spectrogram, or MFCC) over a ~1-second rolling window.
- **TinyML Inference:** Runs a pre-trained machine learning model (trained on a public speech dataset) to classify target commands and reject unknown words.
- **Visual Feedback:** Lights up the corresponding LED and displays the recognized command on the onboard LCD.
- **PC Data Logging & Verification:** Streams raw digital audio samples over **USB-UART** to verify microphone operation, signal conditioning, and sampling configuration.

## Hardware Requirements

- `NtuaBoard_G2` development board (STM32G473RET6)
- Analog microphone with integrated amplifier (e.g., **MAX4466**)
- Jumper wires
- PC for data collection and verification via USB-UART

## Methodology

1. Study the microphone behavior and adjust output signal levels to match the ADC input range.
2. Configure the sampling pipeline (**Timer + ADC + DMA** circular buffer at 16 kHz).
3. Stream and verify sampled audio data on a PC over USB-UART.
4. Implement the DSP pipeline to extract spectral features from the audio stream.
5. Integrate a pre-trained ML model for real-time keyword recognition.
6. Drive LEDs and the LCD display based on the detected command.

## Experimental Evaluation

- Recognition accuracy across different keywords and speakers
- Impact of microphone distance and ambient noise
- Inference latency / response time
- False-positive detection rate

## Timeline

- **Week 1:** Microphone study & wiring, Timer/ADC/DMA setup, USB-UART data streaming, spectral feature extraction algorithm.
- **Week 2:** ML model integration, live voice recognition, LED/LCD output, experimental evaluation, debugging, and lab exercise documentation.
