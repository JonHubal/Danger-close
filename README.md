# Jon's comments about the project as a whole.  Official project documentation is beneath my commentary.
I had little involvement with the project at the beginning due to the fact I was transferred to the group a week after the teams were formed and the direction had been set.

**What I learned -** How well AI can facilitate code and hardware development.  I've seen advertisements for AI tools that take a prompt and present the requester with finished code but hadn't realized how effective that could be.  Our project extended that out into wiring diagrams, troubleshooting recommendations and even suggestions for AI models to use.

**Risks of the project -** The hardware is relatively inexpensive to acquire and code development was fairly straightforward making it easy to misuse.  This sensor could allow criminals to check for the presence of homeowners prior to breaking in.  There are many military applications.

**Problems with the process -** Lack of organization and direction.  There was a brainstorming session, but hands-on development of the code could only be done 1 person at a time.  We didn't effectively assign individual work using a coherent plan.  The initial concept of training the system to detect "Falling" and "Crawling" status failed due to a limitation of the radar sensor. 

**Problems with the device itself -** There is a slight time-delay between real-life motion and the display updating.  The device doesn't consistently identify and display all (up to 3) people in its detection field.  When the path of 2 people cross, the device has difficulty keeping track of the separate targets.

**Changes for future attempts -** We could refine the project by adding a second sensor placed 90 degrees (on its side) and use the former left/right motion input to duplicate up/down.  That would allow us to bring back the "Crawling" and "Falling" status.  Cost would be minimal for a second sensor.  If the second sensor was separate from the first, that may resolve the tracking issues.

**Summary -** Overall, I feel this was a successful project (even if it required slight modification from the initial concept).  I can easily see the benefit to First Responders/emergency services/security.  The device is able to detect up to 3 human targets, read the sensor data and display it in human-readable format as well as present a graphical depiction of distance and motion.



# The Dawgs — AI-Powered mmWave Radar Detection System

> **IT 254 Group Project | Status: In development**

## Project Overview

The Dawgs are developing a Raspberry Pi 5–based radar sensing system using an **HLK-LD2450 24 GHz mmWave sensor** and an AI model. The project's goals are to identify if a human is running, walking, falling, or crawling and then have AI provide appropriate alerts.

The team is experimenting with a **Closed-Form Continuous-Time (CfC) neural network** rather than a LiquidAI LFM, with the aim of using Raspberry Pi resources efficiently. These detection and alert capabilities are **project goals, not yet demonstrated completed features** in the project notes.

## Project Goals

- Collect radar sensor readings using a Raspberry Pi 5.
- Convert raw hexadecimal sensor output into readable information.
- Present detected-object location data in a clear format.
- Collect training data for an AI model.
- Develop a model to distinguish human movements.
- Explore AI corresponding alerts.

## Hardware

| Component | Purpose / status |
| --- | --- |
| Raspberry Pi 5 | Main computing platform |
| HLK-LD2450 24 GHz mmWave radar sensor | Radar sensing and target data |
| Display | Planned output interface |
| Arduino | Listed in the initial hardware plan; specific role not yet documented |
| Custom 3D-printed sensor stand | Holds the HLK-LD2450 upright |

### Radar-to-Raspberry Pi 5 wiring

The following wiring is recorded in the project notes:

| HLK-LD2450 pin | Function | Raspberry Pi 5 connection | Physical pin |
| --- | --- | --- | --- |
| 5V | Power | 5V | 2 or 4 |
| GND | Ground | GND | 6, 9, 14, or 20 |
| TX | Sensor transmit | GPIO 15 (RXD) | 10 |
| RX | Sensor receive | GPIO 14 (TXD) | 8 |

## Software and Tools

The team has used or explored:

- **Python scripts** for sensor connectivity checks, readable radar output, and training-data collection.
- **PyTorch (`torch`)** for AI development.
- **CfC neural networks** as the selected model direction.
- **Homebrew and llama** during model/runtime exploration.
- **Ollama**, which was installed and subsequently uninstalled.
- **`i2c-tools`**, installed during early setup.

## Initial Setup and Testing

The team documented the following commands:

```bash
sudo apt install i2c-tools
i2cdetect -y 1
```

## Development Progress
Pre First Meeting: Aaron Bestler (myself), Jack Curless, Owen McGrath, Jon Hubal, Uriah Blair

- Discussed ideas for the project 
- Jack ordered the HLK-LD2450 
- Uriah researched the cable connections for the sensor and PI

First Group Meeting (10/24): Aaron Bestler (myself), Jack Curless, Owen McGrath (due to other commitments Uriah was not able to attend and because of us texting the wrong phone number Jon was not present) 

- Tested Connectivity to the HLK-LD2450. 
- Had Gemini create a script to verify the connectivity from the HLK with the PI
- After successfully verifying the connectivity to the PI, we had Gemini create a script to make the data human readable as otherwise its just outputted in hexadecimal values 
- Initial script was good for a start
- Went through 4 different variations of the script until arriving at one that presented the information in most concise and easy readable format
- Concluded first meeting 

Second Group Meeting (11/3): Aaron Bestler (myself), Jack Curless, Owen McGrath, Jon Hubal (Uriah had a scheduling conflict but he delivered the sensor stand displayed below to the group) 

- Connected the sensor to the Raspberry Pi 5
- Researched how to install LiquidAI on the Pi
- Found Ollama during research and installed Ollama
- Uninstalled Ollama after further research and concluding it wasn't what we needed 
- During further research landed on llama so we installed Homebrew to install llama
- Installed llama
- Using Closed-Form Continuous Time (CfC) network instead of LiquidAI LFM models because it is a more efficient use of resources
- Installed torch
- Tested first AI script
- Tweaked some parts of the AI script to make the location of the object more understandable and presentable for demo (around this point John and Owen had to leave)
- Used AI to create script that allows the sensor to collect data that the AI on the PI will be trained on
- Ran one iteration of the training data script. Ran into a problem and actually collected 0 data. Turned out the sensor connections to the PI had been messed up
- After fixing the cabling problem with the sensor, ran two iterations of the training data script
- Concluded this meeting

Third Group Meeting (11/19): Aaron Bestler, Uriah Blair, Owen McGrath, Jon Hubal (Jack Curless left early for Thanksgiving break)

- Connected the sensor to the Raspberry Pi 5
- Trained model on crawling, and falling
- Trained the model on the data collected from crawling, falling, walking, and empty room
- Tested the model
- The model REALLY sucked horribly
- Moved to Old Union
- Reset everything up
- Validated sensor is working again
- Retrained the data with more iterations (Uriah Blair left to work)
- The model still sucks after retraining it
- Upon further research we found out the sensor cannot detect change in height so we removed the crawling option and changed it to standing still
- Changed the fields in data_logger.py and test6.py to reflect crawling being standing still now
- Removed the falling class from the AI training file to simplify
- Retrained the model (Owen left for dinner around this point)
- Model is in a "workable" state
- Had Gemini create a script that displayed the data 
- Tested the script, it works well 
- Meeting concluded

## Sensor Stand

A team member designed a **3D-printed stand** to hold the HLK-LD2450 upright. The project document includes photographs of the stand and a sensor dimension diagram.

The notes mention a sensor body diagram of approximately **40 mm × 15 mm**, as well as a proposed stand-related measurement of **45 mm tall × 20 mm wide** and a slot thickness of at least **2 mm**. These stand measurements were recorded as questions and should be verified against the final design before fabrication.

To include the images in this README, add them to the repository (for example, under `images/`) and link them here.

## Team

The project notes identify the following contributors:

- Aaron Bestler 
- Jack Curless
- Owen McGrath
- Jon Hubal
- Uriah Blair

## Documentation Notes

This README was created with the assistance of ChatGPT. It describes the documented design and development progress, rather than claiming that unfinished features are operational. Source code, full installation steps, training results, and a final license were not included in the supplied document.
