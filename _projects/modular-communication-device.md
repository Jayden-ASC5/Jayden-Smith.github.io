---
title: "Modular Communication Device"
category: Class Projects
period: "Capstone Design · Jan – Apr 2025"
image: assets/img/portfolio/mcd-sensor-modules.jpg
summary: >
  A capstone team project with HII Tech: swappable sensor inputs and a wireless system that let people with disabilities send requests to their caregivers.
topics:
  - Assistive Technology
  - Product Design
  - 3D Printing
  - Wireless Embedded Systems
order: 4
---

*Sensor modules with tactile, capacitive and ultrasonic inputs*

A standard call button tells staff that someone needs help, but not what they need or how urgent it is. Our team worked with HII Tech, the research and development arm of the Center for Disability Services, on a device that carries more detail and adapts to what each person can physically operate.

The team was Ethan Wong, Nazir Domena, Tom Kelly, Jerry Zhang, Mitchell Perrone and me. I designed and fabricated modular sensors and the handheld device as one of the team's mechanical engineers.

## How it works

- A **patient device** holds up to four input modules and confirms requests with lights and sound.
- A **server** keeps a queue of requests, ordered by priority and time, and logs completed ones.
- A **nurse device** with a 5-inch screen and three buttons is designed to show and confirm requests.
- The devices use ESP32 microcontrollers and talk over local Wi-Fi, reconnecting automatically if a link drops.

<img src="{{ "/assets/img/portfolio/mcd-system.png" | relative_url }}" alt="System block diagram" style="display:block; margin:0 auto; max-width:min(100%, 700px)">

*System layout: patient devices, server and nurse devices*

## Sensor modules and device frames

Each input is a separate module that slides into the patient device, so it can be a push button, a touch pad or a wave sensor. The frames were 3D printed, and the patient device came out at about 10 x 2.5 x 2.75 inches and 1.4 lb. We ran stress analysis on the frames to check that they could take knocks in daily use.

<div style="display:flex; flex-wrap:wrap; gap:8px; justify-content:center; align-items:center">
  <img src="{{ "/assets/img/portfolio/mcd-button-module.png" | relative_url }}" alt="Exploded view of a button module" style="width:min(48%, 300px); height:auto">
  <img src="{{ "/assets/img/portfolio/mcd-patient-device.png" | relative_url }}" alt="Exploded view of the patient device" style="width:min(48%, 300px); height:auto">
</div>

*Exploded views of a button module and the patient device*

<div style="display:flex; flex-wrap:wrap; gap:8px; justify-content:center; align-items:center">
  <img src="{{ "/assets/img/portfolio/mcd-nurse-device.png" | relative_url }}" alt="Exploded view of the nurse device" style="width:min(48%, 300px); height:auto">
  <img src="{{ "/assets/img/portfolio/mcd-stress.png" | relative_url }}" alt="Stress analysis of the patient device frame" style="width:min(48%, 300px); height:auto">
</div>

*The nurse device, and a stress analysis of the patient device frame*

## Where we got to

By the end of the semester we had working two-way communication between the patient device and the server, four prototype input devices, finished frames for both devices and a working battery system.

The nurse device software was not finished, so requests were checked on the server's serial output, and the system has not been tested with users. It was handed on as a prototype for a following team to complete.
