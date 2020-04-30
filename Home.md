### Aim
Create software to robustly count vehicles using a Raspberry Pi and a Raspberry Pi camera. Initially will work with the Raspberry Pi 4 but hopefully will also be able to work with older models. 

### Roadmap
There are four steps
1. Acquire images in a robust manner that minimize system overhead (e.g. 3 frames at max FPS, followed by half a second gap?)
2. Detect cars in these images and estimate their speed
3. Record number of cars (and if easily possible, bicycles and people)
4. Store this information on a central server


### Steps to an alpha release
- get it running on one Raspberry Pi
- set up two Raspberry Pi facing the same street and ensure that they report the same numbers
- set up secure server to store reported number
- basic reporting of the observed counts on a website
- backups of the data


