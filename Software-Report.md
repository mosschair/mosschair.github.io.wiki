The software of the MOSSChair is split into 3 main categories, all running on an NVIDIA Jetson Nano with Python 3.6.9:
* The navigation software
* The object detection software
* The robotic arm software

#  1. **The Navigation Software**

The navigation software itself is made of two different parts:

* **The control_chair folder**: this is the main part of the navigation software, and it contains all the functions we have used to implement the different navigation modules of the MOSSChair

* **nav_algorithm folder**: this folder contains code that we have started writing in order to kick start future teams' work towards an autonomous navigation algorithm using LIDAR. Autonomous navigation was one of our reach goals, and despite not having the time to implement it during the scope of this project, the files in this folder might help future teams get started with the implementation of the LIDAR navigation module.

* **requirements.txt**: this file contains all the required libraries to create a working virtual environment for the navigation module of the wheelchair.


## **control_chair:**
This navigation subfolder contains the following files:

### **control_chair_keys.py**

* **Description**: This module facilitates key-based control of the wheelchair using a keyboard interface.

* **Main Functions**: Captures key presses to command wheelchair movements such as forward (up arrow), backward (down arrow), turning (right arrow for right turns, left arrow for left turns) and stopping (on key release).

* **Dependencies:**

**Libraries**: serial, curses

**Hardware**: Arduino (commands are sent via serial communication)

**Configurations**: System configurations for serial ports.


### **control_chair_speech.py**

* **Description**: Manages voice command recognition to control the wheelchair.

* **Main Functions**: Processes spoken commands to control the wheelchair's movements.

* **Dependencies:**

**Libraries**: sys, os, pyaudio, serial, google.cloud.speech

**External Files**: mosschairkey.json for Google Cloud credentials to use the Speech-to-Text API.

**Hardware**: Microphone and Arduino for receiving voice commands and sending them to the wheelchair respectively.


### **control_chair.ino**

* **Description**: Code uploaded on the Arduino used by all the Python files for the wheelchair control.

* **Main Functions**: Waits for commands via serial input and sends corresponding PWM signals to the motors.

* **Dependencies:**

**Hardware**: Arduino.


### **test_audio.py**

* **Description**: Tests the functionality of the microphone setup for audio input.

* **Main Functions**: Records and plays back audio from the microphone to ensure it's functioning correctly.

* **Dependencies**:

**Libraries**: pyaudio

**Hardware**: Microphone, typically a USB microphone as specified in the script.



### **test_speech.py**

* **Description**: Tests the speech recognition functionality that will be used in the wheelchair control.

* **Main Functions**: Continuously captures audio and prints recognized speech to verify the accuracy and responsiveness of the speech recognition system.

* **Dependencies**:

**Libraries**: sys, os, time, threading, pyaudio, google.cloud.speech

**External Files**: mosschairkey.json to authenticate Google Cloud API requests.
mosschairkey.json

**Description**: Stores authentication keys for Google Cloud services used by the speech recognition modules.

**Main Functions**: Provides necessary credentials to authenticate and authorize API requests to Google Cloud Speech services.

**Dependencies**: Used by control_chair_speech.py and test_speech.py.


## **nav_algorithm:**
This navigation subfolder contains the package RPLidar along with its following dependant files:

### **navigate.py**

* **Description**: This module utilizes the RPLidar for navigation tasks, processing sensor data to make movement decisions based on object proximity and direction.

* **Main Functions**: Implements functions to determine whether to stop, turn left, or turn right based on object distances and angles.

* **Dependencies:**

**Libraries**: sys, time, rplidar

**External Packages**: RPLidar package for interfacing with the RPLidar hardware.

**Hardware**: RPLidar A1 sensor connected to the NVIDIA Jetson Nano via serial port. 


### **rplidar.py**

* **Description**: Provides the interface for interacting with the RPLidar, handling low-level commands and data processing to facilitate lidar operations like scanning and motor control.

* **Main Functions**:  Includes methods for starting/stopping the motor, handling scans, and processing returned data to extract measurements.

* **Dependencies:**

**Libraries**: logging, sys, time, codecs, serial, struct, collections.namedtuple

**Hardware**: RPLidar A1 sensor connected to the NVIDIA Jetson Nano via serial port. 



### **test.py**

* **Description**: Tests the functionality of the RPLidar by initiating scans and printing out information and health statuses.

* **Main Functions**: Demonstrates how to interact with the RPLidar using the developed API to fetch sensor information and perform scans.

* **Dependencies**:

**Libraries**: rplidar

**Hardware**: RPLidar A1 sensor connected to the NVIDIA Jetson Nano via serial port.


## **requirements.txt**

This file contains all the required libraries (and specifically the required version of these libraries) needed to successfully run any python file within the navigation folder. In order to download these requirements without causing further dependency issues, a virtual environment specific to this project must be created.

The following steps can be followed to create a virtual environment with the required dependencies:
1. Create a virtual environment: python3 -m venv [env name] i.e. python3 -m venv nav_env
2. Activate the virtual environment: source [env name]/bin/activate i.e. source nav_env/bin/activate
3. Install all the libraries: pip3 install -r requirements.txt


# 2. **The Object Detection Software**


