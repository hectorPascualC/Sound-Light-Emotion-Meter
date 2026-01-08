# Sound & Light Emotion Meter

This repository contains the full source code of the project **Sound & Light Emotion Meter**, developed for the subject *Tangible Interaction*.

The project explores how **tangible interaction and visual feedback** can be used to help regulate noise levels in classroom environments, especially with young children and children with autism spectrum disorder (ASD).

Instead of displaying numerical values or using verbal warnings, the system provides **clear, non-verbal visual feedback** through a traffic-light metaphor and expressive visuals, encouraging self-regulation and emotional awareness.


## Project overview

The system is composed of two main parts:

- **Arduino**  
  - Reads ambient sound using a DFRobot Analog Sound Sensor V2  
  - Applies calibration, signal smoothing, and temporal confirmation  
  - Determines the current noise state (silence, low, medium, high)  
  - Outputs the state using LEDs and serial messages  

- **Processing**  
  - Receives the state from Arduino via serial communication  
  - Displays an expressive, animated face and background colors  
  - Uses smooth transitions to avoid abrupt visual changes  

Both parts are designed to be **modular, readable, and easy to adapt** to different classroom contexts.


## Educational focus

This project does **not aim to measure sound in decibels**, but to interpret **classroom situations** in a way that is understandable for children.

Key design principles include:
- Non-verbal communication
- Visual clarity
- Emotional expressiveness
- Stability and predictability
- Inclusion-friendly interaction


## Repository structure

```

/pr              → Arduino source code (.ino)
/faceProcessing  → Processing visualization code (.pde)

```

Each folder can be opened and executed independently using the standard Arduino IDE and Processing environment.


## 🔧 Requirements

- Arduino UNO (or compatible)
- DFRobot Analog Sound Sensor V2
- Arduino IDE
- Processing
