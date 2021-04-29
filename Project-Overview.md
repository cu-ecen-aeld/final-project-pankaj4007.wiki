# Overview
The objective of the project is to communicate between two BeagleBone Black using a server-client implementation. Client would be reading the data from the fingerprint sensor and IR Sensor and sending it across the server.
This project is a prototype for a security system that provides authentication using a fingerprint scanner. The IR sensor in addition detects the presence of a person and activates the fingerprint sensor.
PS: IR Sensor was not included because it had some hardware issue and was not giving correct readings.


# Goals and Motivation
Goal of the project is to design a security platform on BeagleBone Black using custom Linux setup by buildroot environment. 
We would be using the fingerprint sensor for authentication and two beaglebone blacks to implement a client-server communication.

The motivation for our project is to take a deeper dive into the concepts learned in ECEN 5713 and apply them in real world applications. 
![Block Diagram](https://github.com/cu-ecen-5013/final-project-pankaj4007/blob/master/diagrams/Updated%20AESD%20Block%20diagram.jpeg)


# Target Build System
Project would be based on buildroot.

# Hardware Platform
Project would require two BeagleBone Black, fingerprint sensor(GT-521F32) and an IR Module

# Open Source Projects Used
We do not intend to use any open source projects

# Previously Discussed Content
We would be using socket server program used in assignment5 and kernel driver implementation on buildroot similar to assignment 8

# New Content
1. Client Server implementation between boards
2. Inter-process communication using Message Queues
3. Interfacing a sensor using UART
4. Kernel Driver for UART communication

# Shared Material
We do not intend to use any shared material from other courses.

# Source Code Organization
Buildroot Repository will be hosted at [Buildroot base](https://github.com/cu-ecen-5013/final-project-pankaj4007)

Application code will be hosted in a repository at [Source Code](https://github.com/cu-ecen-5013/final-project-adityavarshney100)

# Group Overview

## Team project members:

Pankaj Solanki : Partial buildroot on beaglebone, Socket implementation, message queues and ,fingerprint interfacing(Built-in)
Aditya Varshney: Partial buildroot on beaglebone, shared memory implementation, custom uart driver, IR sensor interfacing

# Schedule Page
[Project Schedule](https://github.com/cu-ecen-5013/final-project-pankaj4007/wiki/Project-Schedule)