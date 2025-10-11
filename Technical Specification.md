# Technical Specification

This document outlines the technical specifications of the hardware and software involved in the prototype implementation.

## Installation

The installation is responsible for rendering graphical output as vector lines for display using a laser projection. The graphical output is determined by textual content fetched from the web API.

### Software

#### Display / Projection

#### Backend Services

### Hardware

The physical installation has two major components: 

A weatherproof compute module, such as a raspberry Pi, with an internet connection and power source. The compute module is responsible for loading data from the cloud service and rendering it into vector graphic output which is then used to drive the projector. 

A galvanometer-based laser projection system with appropriately high scan angle and kilo points per second (kpps), and relatively low beam divergence. The scan angle would need be large enough to support projection on the bridge surfaces from the mounting location of the projector, and the kpps and beam divergence would need to be appropriate to support the level of detail required to project the styled text onto the bridge. 

These components should be mounted high above the ground on the bridge structure to ensure they are protected from the elements (e.g., the site is a drainage way, which can flood during heavy rain) and from passers-by who may cause damage to the system. 

## Editor

Mobile first web application for authoring text content.... 

### Software

- React
- Vite

#### Backend Services

Calls web API to post text content (stories)

### Hardware

Targets a broad range of mobile devices, requiring minimal system specifications, a web browser and cellular internet connection are the primary requirements 