# Overview
The project will create a network simulator in a Linux SBC with easy-to-use web UI.

When testing applications, developers may need to test the application under various network condition e.g., low bandwidth link or satellite link to test the user experience. This project will be helpful for developers who are not familiar with Linux networking system to quickly set up the network environments.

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

# Open Source Projects Used
The open source projects we used:
  * civetweb for embedded web server
  * svelte for writing front end
  * tailwindcss and shadcn-svelte for UI components

# Previously Discussed Content
We write C code to read/write profiles, executing 'tc' commands.

# New Content
  * Linux networking
  * Embedded frontend development

# Shared Material
N/A

# Source Code Organization
Buildroot Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Schedule Page
[Link](https://github.com/users/nantapon/projects/1/views/1)