# Overview
The project will create a network simulator in a Linux SBC. The network simulator will have a web UI.

When testing applications, developers may need to test the application under various network condition e.g., low bandwidth link or satellite link to test the user experience.

The network simulator will have the following capabilities:
  * Support latency
  * Support bandwidth limitation
  * Support saving and restoring configuration

The goals are:
  1. apply and customize buildroot to create a Linux image to run on a device
  2. apply Linux kernel's networking capability to simulate network

![image](https://github.com/cu-ecen-aeld/final-project-nantapon/assets/30545421/5f621f4a-87f4-4a6e-ba11-9a916bdc0195)


# Target Build System
We will use buildroot.

# Hardware Platform
We plan to use rock5b. The current release of buildroot supports rock5b: [Link](https://github.com/buildroot/buildroot/tree/master/board/radxa/rock5b)


# Open Source Projects Used
We plan to use open source web framework and backend. Details TBD.

# Previously Discussed Content
N/A

# New Content
  * Linux networking

# Shared Material
N/A

# Source Code Organization
Buildroot Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Schedule Page
[Link](https://github.com/users/nantapon/projects/1/views/1)