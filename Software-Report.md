# MOSSChair Software Report


Before diving into the specifics, it's important to note that all Python code for the MOSSChair project is executed on an NVIDIA Jetson Nano with Python version 3.6.9 installed. Additionally, Arduino scripts (file extension .ino) are uploaded to an Arduino board that communicates with the NVIDIA Jetson Nano via serial connection.


### **Initial Setup**

In order to connect to your NVIDIA Jetson Nano, you will need access to a monitor, keyboard, and mouse to get the NVIDIA Jetson Nano up and running for the first time. Afterwards, however, it is possible to connect to it remotely by SSH from any laptop/computer. In order to do this, make sure the device you are establishing your remote SSH connection from is connected to the same Wi-Fi network as the NVIDIA Jetson Nano. Then, use your command line to execute the following command: ssh username@nano_ip_address 

You will then be prompted to enter the password that you have set for your NVIDIA Jetson Nano during the initial setup of the device. If the login is successful, you should now be granted access over the Jetson Nano's command line. 

In order to run any of the Python files, run the following command: sudo python3 [file_name].py, i.e. sudo python3 inference.py for a python file named inference.py

The software of the MOSSChair is split into 3 main categories:
* The navigation software
* The object detection software
* The robotic arm software


#  1. **The Navigation Software**

The navigation software itself is made of two different parts:

* **The control_chair folder**: this is the main part of the navigation software, and it contains all the functions we have used to implement the different navigation modules of the MOSSChair

* **nav_algorithm folder**: this folder contains code that we have started writing in order to kick start future teams' work towards an autonomous navigation algorithm using LIDAR. Autonomous navigation was one of our reach goals, and despite not having the time to implement it during the scope of this project, the files in this folder might help future teams get started with the implementation of the LIDAR navigation module.

* **requirements.txt**: this file contains all the required libraries to create a working virtual environment for the navigation module of the wheelchair.


## **Subcomponents**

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

The files directly used in the control_chair folder are control_chair_keys.py, control_chair_speech.py, and control_chair.ino. The following is a flow chart of what these files depend on to run:

![image](https://github.com/mosschair/mosschair.github.io/assets/167789006/c65ae543-57f9-4cee-9bc2-da1c1658e136)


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

**Libraries**: logging, sys, time, codecs, serial, struct

**Hardware**: RPLidar A1 sensor connected to the NVIDIA Jetson Nano via serial port. 



### **test.py**

* **Description**: Tests the functionality of the RPLidar by initiating scans and printing out information and health statuses.

* **Main Functions**: Demonstrates how to interact with the RPLidar using the developed API to fetch sensor information and perform scans.

* **Dependencies**:

**Libraries**: rplidar

**Hardware**: RPLidar A1 sensor connected to the NVIDIA Jetson Nano via serial port.

Below is the flowchart of the dependencies among the nav_algorithm files:

![image](https://github.com/mosschair/mosschair.github.io/assets/167789006/7697961c-9195-4867-b17a-23b47d0839d4)



## **requirements.txt**

This file contains all the required libraries (and specifically the required version of these libraries) needed to successfully run any python file within the navigation folder. Each dependency is on an individual line in the file with the format: [package_name]==[package_version]. For example, a line with 'numpy==1.19.4' indicates that the 1.19.4 version of the numpy library needs to be installed for the code to run correctly. 

In order to download these requirements without causing further dependency issues, a virtual environment specific to this project must be created.

The following steps can be followed to create a virtual environment with the required dependencies:
1. Create a virtual environment: python3 -m venv [env name] i.e. python3 -m venv nav_env
2. Activate the virtual environment: source [env name]/bin/activate i.e. source nav_env/bin/activate
3. Install all the libraries: pip3 install -r requirements.txt


No extra software set up is needed for this section. Please ensure your hardware is correctly set up by consulting our project's hardware report. 



# 2. **The Object Detection Software**

The object detection software is made of one main module (inference.py) and its dependencies. The object detection folder also contains a "scripts" folder. 

## **Subcomponents**

### scripts folder

This folder contains miscellaneous scripts that are a part of the Jetson Inference package that can be used to test the functionality of the inference with different types of object detection models.

### **inference.py**

* **Description**: This module utilizes the Jetson Inference library to perform object detection using an SSD-Inception-V2 deep learning model on live video input from a camera.

* **Main Functions**:  Sets up the neural network and camera, continuously captures video frames, performs object detection on these frames, and displays the results.

* **Dependencies:**

**Libraries**: jetson_inference, jetson_utils

**Models**: Utilizes pre-trained models like "ssd-mobilenet-v2" and "ssd-inception-v2" for detecting objects. The choice between models can be adjusted based on detection needs and processing capabilities. In this case, the models are pre-trained on Microsoft's COCO dataset.

**Hardware**: NVIDIA Jetson module (specifically utilizing GPU for neural network inference) and a compatible MIPI CSI Camera (in the case of this project, a Raspberry Pi V2 NoIR camera, although any MIPI CSI camera should work).

**SETUP NOTE**: Because of the fact that the Jetson Inference package used for the inference.py file contains lots of large modules, it was impossible to place everything in this repository. The required packages are however stored on the NVIDIA Jetson Nano and if needed, the required packages can be built by executing the following commands::
1. sudo apt-get update
2. sudo apt-get install git cmake libpython3-dev python3-numpy
3. git clone --recursive --depth=1 https://github.com/dusty-nv/jetson-inference
4. cd jetson-inference
5. mkdir build
6. cd build
7. cmake ../
8. make -j$(nproc)
9. sudo make install
10. sudo ldconfig

Below is the dependency flow chart for the object detection software:

![image](https://github.com/mosschair/mosschair.github.io/assets/167789006/36e64136-acba-411b-904e-83b9854723ac)


# 3. **The Robotic Arm Software**

The main module behind the robotic arm software of this project is an Arduino script controlling the stepper motors of the MOSSChair's robotic arm. Just like the LIDAR-based navigation previously mentioned, the robotic arm was one of the modules that we did not have time to fully implement but still laid the groundwork for. This was done with the goal that future teams could slowly expand on the software modularity of the project and implement additional control functions, including integrating the robotic arm software with the object detection software.


## **Subcomponents**

### **robotic_arm_control.ino**

* **Description**: This module controls the movement of a robotic arm by managing multiple servos corresponding to the thumb, index finger, major (majeure) finger, ring finger, pinky, and wrist joints of the MOSSChair's robotic arm (view hardware report for more details).

* **Main Functions**: Initializes servos to specific digital pins, defines motion routines (virtual, rest, max) to move the servos to predefined positions.

* **Dependencies:**

**Hardware**: The module directly interfaces with servo motors, which are connected to designated digital pins on an Arduino board.

Below is the dependency flow chart for the robotic arm software:

![image](https://github.com/mosschair/mosschair.github.io/assets/167789006/109115c7-9d20-4c6e-a394-40cc2d5d523b)




