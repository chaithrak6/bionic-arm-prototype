# bionic-arm-prototype

EMG-controlled bionic arm prototype designed to replicate selected human hand movements using muscle signal processing, embedded systems, robotics and sensory feedback.

## Project Overview

The Bionic Arm project aims to develop a cost-effective prosthetic hand that replicates selected functions of a natural human hand and improves independence for individuals with upper-limb loss.

The proposed system uses Electromyography (EMG) signals to detect muscle activity. These signals are processed by a microcontroller to control the movement of the prosthetic hand.

The project also explores touch sensing and sensory feedback to provide information about contact with objects.

## Hardware Components

- Microcontroller
- Myo Armband / EMG Sensors
- EMG Electrodes and Amplifier
- Servo Motors / Actuators
- Touch / Pressure Sensors
- Rechargeable Battery
- Battery Protection Circuit
- Flexible PCBs
- Custom Motherboard (PCB)
- 3D Printed Prosthetic Hand
- TENS Unit (proposed feedback subsystem)

## Software and Technologies

- Embedded C / C++
- EMG Signal Acquisition and Processing
- Convolutional Neural Network (CNN)
- Machine Learning and Pattern Recognition
- Microcontroller-based Signal Processing
- Touch Sensor Data Processing
- Calibration Software
- Real-time Motor Control

## Working Principle

1. **EMG Signal Collection:** Muscle activity is captured using EMG sensors, with Myo Armband-based data collection considered for the system.

2. **Signal Preprocessing:** The collected EMG signals are preprocessed to prepare them for analysis.

3. **CNN Model Training:** A 2D Convolutional Neural Network (CNN) is used for EMG pattern recognition and movement classification.

4. **Model Deployment:** The trained and fine-tuned model is compressed and deployed on the microcontroller for on-device processing.

5. **Movement Control:** The microcontroller interprets the recognized muscle activity and controls motors or actuators to perform the corresponding hand movements.

6. **Touch Sensing:** Pressure sensors detect contact between the prosthetic hand and objects.

7. **Sensory Feedback:** Touch information is intended to support a feedback mechanism for the user.

8. **Power Management:** A battery and protection circuit provide and manage power to the system.

## Project Objectives

- Develop an EMG-controlled bionic prosthetic hand.
- Collect and process muscle activity signals.
- Implement CNN-based EMG pattern recognition.
- Deploy a trained model on a microcontroller.
- Enable real-time prosthetic hand movement control.
- Integrate touch sensors and explore sensory feedback.
- Develop a cost-effective prosthetic solution.

## Project Status

Prototype / Development

The project explores EMG signal acquisition, CNN-based pattern recognition, embedded deployment, prosthetic movement control and sensory feedback. Additional implementation details, circuit diagrams, source code, PCB designs and testing results will be added as development progresses.

## Safety Notice

This is an experimental prototype and not a certified medical device.

The proposed TENS subsystem must not be connected to a person without appropriate medical supervision and electrical safety validation. Battery and stimulation circuits require proper safety assessment.

## Future Improvements

- Improve EMG signal accuracy and reliability.
- Enhance CNN-based gesture recognition.
- Improve real-time processing and response time.
- Enhance finger movement and grip control.
- Optimize power consumption.
- Improve touch sensing and sensory feedback.
- Develop a more compact and comfortable prosthetic design.

## Project Demonstration

### Bionic Arm Prototype – Working Video

[Click here to view the Bionic Arm demonstration](./bionic_arm_prototype2.mp4)
