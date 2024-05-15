# Overview
The project will create a network simulator in a Linux SBC with easy-to-use web UI.

When testing applications, developers may need to test the application under various network condition e.g., low-bandwidth link, high-loss link or satellite link to test the user experience. This project will be helpful for developers who are not familiar with Linux networking system to quickly and confidently set up the network environments with desired characteristics.

The network simulator will have the following capabilities:
  * Simulate latency
  * Simulate bandwidth limitation
  * Simulate packet loss
  * Support saving and restoring profiles

The goals of the project are:
  1. apply and customize buildroot to create a Linux image to run on a device
  2. apply Linux kernel's networking capability to simulate network

![image](https://github.com/cu-ecen-aeld/final-project-nantapon/assets/30545421/ac3e9f6c-fcba-4e53-969f-42be2383c98c)

# Target Build System
We will use buildroot.

# Hardware Platform
We plan to use rock5b. The current release of buildroot supports rock5b: [Link](https://github.com/buildroot/buildroot/tree/master/board/radxa/rock5b)

We choose rock5b instead of raspberry pi 3b because Raspberry pi's gigabit Ethernet is connected to USB hub and has less bandwidth.

# Open Source Projects Used
The open source projects we used:
  * [civetweb](https://github.com/civetweb/civetweb) for embedded web server
  * [cJSON](https://github.com/DaveGamble/cJSON) for processing json in C
  * [svelte](https://svelte.dev/) for writing front end
  * [tailwindcss](https://tailwindcss.com/) and [shadcn-svelte](https://shadcn-svelte.com/) for UI components

# Previously Discussed Content
We write C code to read/write profiles, executing 'tc' commands. The course content on system programming is helpful.

# New Content
  * Linux networking. [Network Principles in Practice](https://www.coursera.org/learn/npp-linux-networking) also offered by Boulder is very heplful.  
  * Embedded frontend web server
  * Web UI

# Shared Material
N/A

# Source Code Organization
Buildroot Repository and application code are hosted at [Link](https://github.com/nantapon/final-project-assignment-nantapon).

# Schedule Page
[Link](https://github.com/users/nantapon/projects/1/views/1)

# Student Video Demo
[Link](https://github.com/cu-ecen-aeld/final-project-nantapon/wiki/Nantapon's-Final-Project-Video)