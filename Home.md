### Aim
Create software to rubstly count vehicals using a raspberry pi and a raspberry pi camera. Initially will work with the raspberry pi 4 but hopefully will also be able to work with older models. 

### Roadmap
There are four steps
1. Aquire images in a robust manner that minimize system overhead (e.g. 3 frames at max FPS, followed by half a second gap?)
2. Detect cars in these images and estimate their speed
3. Record number of cars (and if easily possible, bicycels and people)
4. Store this information on a central server