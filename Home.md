# Weather Monitoring for Greenhouse Farm

# Overview
This project involves designing and implementing a prototype weather monitoring system tailored for a greenhouse farm. The system will utilize temperature and humidity sensors to continuously track the internal environment of the greenhouse. Sensor readings will be collected, accessed, and displayed, enabling effective analysis of environmental conditions within the farm.
The SHT21 sensor would measure the temperature and the HTU21 sensor would measure the humidity from the designated atmosphere. The project is intended to be built on a Raspberry Pi. And the sensors shall use I2C protocol.

The image for the Raspberry Pi-3B will be created with Buildroot and include necessary drivers and applications to communicate with the modules and provide methods to access the data collected.

# Goals
Develop a compact, cost-effective, low-power, and portable system that is simple and quick to assemble and configure.
Ensure the sensors provide the highest possible accuracy in readings.

# Motivation
Recently, there has been a growing awareness about health, with people increasingly focused on what they consume. Organic farming is widely regarded as one of the best ways to cultivate nutritious food. However, achieving an economically viable farming model in a controlled environment requires a quality growth medium for plants. Humidity and temperature are two key factors in maintaining this balance.

In this project I intend to learn about:
1. Build image of the Raspberry Pi-3B board.
2. Gain hands-on practice on Raspberry Pi board to build the project on buildroot.
3. Intergate the sensor based on I2C protocol.
4. Display the readings of the sensor on the console.

# Block Diagram

![Screenshot 2024-11-12 004240](https://github.com/user-attachments/assets/c2afe923-c7f4-401f-9441-9d708ac958eb)

# Targeted Build System
I intend to implement the project using the Buildroot build system.

# Hardware Platform
1. Raspberry Pi-3B
2. SHT 21 sensor
3. HTU 21 sensor

# Open Source Projects Used
I am still exploring means and methods.
1. I2C interfacing SHT21 sensor [Link](https://forums.raspberrypi.com/viewtopic.php?t=7086) 
2. Detect Temperature and Humidity With Raspberry Pi [Link](https://www.instructables.com/Detect-Temperature-and-Humidity-With-Raspberry-Pi-/)

# Previously Discussed Content
I may reference previous work from the course on QEMU, Buildroot system, and file systems.

# New Content
1. Customizing images for Raspberry Pi.
2. Buildroot system for Raspberry Pi.
3. Communication using I2C protocol for the sensors.

# Shared Material
NA

# Source Code Organization
1. Buildroot [Link](https://github.com/Buff-Chandan/AESD-ECEN-5713-Final-Project-Buildroot-Buff-Chandan)
2. Application [Link](https://github.com/Buff-Chandan/AESD-ECEN-5713-Final-Project-Application-BuffChandan)

# Group Overview
I'll be working solo on the project.
Chandan Mohanta ([chmo9786@colorado.edu](mailto:chmo9786@colorado.edu))

# Schedule Page
[Link](https://github.com/users/Buff-Chandan/projects/3/views/1)

# Video Demo
[Link](https://github.com/cu-ecen-aeld/final-project-Buff-Chandan-1/wiki/Chandan's-Final-Project-Video)