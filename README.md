# Mini smart home

A small smart home we built to finish our Mind Cloud training in 2024: a door that recognises your face, sensors that react to the room, and a control panel on the computer.

- **Door:** opens with a face it knows, a keypad password, or a button on the control panel
- **Alarm:** when the house is locked, a motion sensor sends a warning
- **Lights:** come on when it gets dark
- **Fan:** speeds up as the room gets hotter

The house runs on an ATmega8 chip on a circuit board we designed. The computer handles the camera and talks to the chip over USB.

![The circuit board](Microcontroller%20%26%20Hardware/Altium%20-%20Shc%20%26%20PCB%20Pictures/PCB-Top..png)

## What's here

| Folder | Contents |
|---|---|
| `Computervision` | Face recognition and the control panel (Python) |
| `Microcontroller & Hardware` | Code for the chip, wiring pictures and pin maps |
| `Final Report & Deliverables` | Final report and circuit board files (Altium) |

## Run the control panel

You need a webcam. The `dlib` package can take a while to install. Run this from the main folder:

```bash
pip install -r Computervision/requirements.txt
python Computervision/face_detection_with_gui.py
```

To teach it a face, put a photo in `Computervision/Database` named after the person, such as `badr.jpg`. Photos stay on your computer.

The door, keypad and sensors need the hardware, connected on port `COM4`. You can see the circuit in our [Tinkercad simulation](https://www.tinkercad.com/things/emIDLEaHkLq-mindcloud-megaproject-microcontroller-team-11).

## Made by

Team 11: Lojine Sameh, Badr Elsayed and Amir Kaseb.
