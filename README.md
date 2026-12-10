# bionic-arm-prototype
EMG-controlled bionic arm prototype with touch sensing and embedded systems-based sensory feedback.

## Project Overview

The Bionic Arm Prototype is an embedded systems and electronics project aimed at developing a prosthetic hand that can interpret muscle activity and provide sensory feedback.

The system is designed to use Electromyography (EMG) sensors to detect muscle activity, a microcontroller to process signals, and motors or actuators to control hand movements.

Touch sensors are intended to detect contact with objects and support a sensory feedback mechanism.

## Hardware Components

- Microcontroller (STM32 / Arduino / ESP32)
- Rechargeable Li-ion / Li-Po Battery
- Battery Protection Circuit
- Flexible PCBs
- EMG Pads
- EMG Amplifier
- TENS Unit (proposed feedback subsystem)
- Touch Sensors
- 3D Printed Prosthetic Hand
- Custom Motherboard (PCB)
- Servo Motors / Actuators

## Software and Technologies

- Embedded C / C++
- MicroPython
- EMG Signal Processing
- Touch Sensor Data Processing
- Feedback Calculation Algorithms
- Calibration Software
- UART / I2C / SPI Communication Protocols

## Working Principle

1. **Signal Capture:** EMG pads detect electrical activity associated with muscle contractions.

2. **Signal Processing:** The EMG signals are amplified and processed by the microcontroller.

3. **Motion Execution:** The controller generates signals to operate motors or actuators and move the prosthetic fingers.

4. **Touch Sensing:** Sensors on the fingers detect physical contact with objects.

5. **Sensory Feedback:** Touch information is intended to support a feedback mechanism for the user.

6. **Power Management:** A rechargeable battery and protection circuit provide and manage electrical power.

7. **System Integration:** A custom PCB and flexible PCBs connect the electronic subsystems.

8. **Calibration:** Software-based calibration is intended to adjust signal thresholds and movement responses.

## Project Objectives

- Develop an EMG-controlled prosthetic hand.
- Implement muscle signal processing.
- Enable controlled finger movements.
- Integrate touch sensing.
- Explore sensory feedback mechanisms.
- Improve hardware and software integration.

## Project Status

Prototype / Development

More details, circuit diagrams, source code, PCB designs and testing results will be added as the project progresses.

## Safety Notice

This is an experimental prototype, not a certified medical device.

The proposed TENS subsystem must not be connected to a person without appropriate medical supervision and electrical safety validation. Battery and stimulation circuits require proper safety assessment.

## Future Improvements

- Improve EMG signal accuracy.
- Enhance finger movement control.
- Optimize power consumption.
- Improve prosthetic hand design.
- Develop sensory feedback functionality.
- Improve calibration and response time.

  ## Project Demonstration

### Bionic Arm Prototype – Working Video

Watch the demonstration video below:

[Click here to view the Bionic Arm demonstration](./bionic_arm_prototype2.mp4)
