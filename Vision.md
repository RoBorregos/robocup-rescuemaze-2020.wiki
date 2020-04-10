## Overview
This area is for the vision Robot.
We use OpenMV cams sending one PWM signal to Arduino.
## Tech used
Pyhton, Visual Studio code, OpenMV IDE
## Colors
we use the function "find blobs" in the OpenMv IDE and Color Tracking Thresholds whit the LAB values to find the colors. You need the maximum an min of LAB values 
### Color tracking
```python
import sensor, image, time,pyb
from pyb import Pin, DAC
# Color Tracking Thresholds (L Min, L Max, A Min, A Max, B Min, B Max)
thresholds = [(30, 100, 15, 127, 15, 127), # generic_red_thresholds
              (30, 100, -64, -8, -32, 32), # generic_green_thresholds
              (50, 70, -9, 11, 55, 70)] # generic_yellow_thresholds
# Codes are or'ed together when "merge=True" for "find_blobs".

sensor.reset()
sensor.set_pixformat(sensor.RGB565)
sensor.set_framesize(sensor.QQVGA)
sensor.skip_frames(time = 2000)
sensor.set_auto_gain(False) # must be turned off for color tracking
sensor.set_auto_whitebal(False) # must be turned off for color tracking
clock = time.clock()

while(True):
    clock.tick()
    img = sensor.snapshot()
    for blob in img.find_blobs([thresholds[1]], pixels_threshold=100, area_threshold=100, merge=True):
            img.draw_rectangle(blob.rect())
            img.draw_cross(blob.cx(), blob.cy())
            img.draw_string(blob.x() + 2, blob.y() + 2, "verde")
            dac = DAC('P6')#Select pin whit DAC or ADC
            dac.write(255)  # output between 0 and 255
    print(clock.fps())

```
## Letters
we use the function "find template" in the OpenMv IDE. You havo to take pictures of your letters, and convert to .pgm. The pictures need to have 32 x 32 size.
``` python
import time, sensor, image, pyb
from image import SEARCH_EX, SEARCH_DS
templatehe = image.Image("/h.pgm")
templateu = image.Image("/u.pgm")
templates = image.Image("/s.pgm")

clock = time.clock()

# Run template matching
while (True):
    clock.tick()
    img = sensor.snapshot()
    pyb.LED(1).off()
    pyb.LED(2).off()
    pyb.LED(3).off()
    h = img.find_template(template, 0.70, step=4, search=SEARCH_EX) #, roi=(10, 0, 60, 60))
    s = img.find_template(templates, 0.70, step=4, search=SEARCH_EX) #, roi=(10, 0, 60, 60))
    u = img.find_template(templateu, 0.70, step=4, search=SEARCH_EX) #, roi=(10, 0, 60, 60))
    if r:
        img.draw_rectangle(h)
        pyb.LED(1).on()#turn Led 1 on
        print("HHHHHHHHHHHHHHHH!!!")
    elif s:
        img.draw_rectangle(s)
        pyb.LED(3).on()#Turn led 3 on
        print("S!!!")
    elif u:
        img.draw_rectangle(u)
        pyb.LED(2).on()# Turn led 2 on
        print("u!!!")
    print(clock.fps())

```
## Instalation Requirements
Download [OpenMV IDE](https://openmv.io/pages/download)
## Additional modifications and improvements
You memory may be full if you use a lot of templates, be carefull. Check the Color tresholds and change iti if it is necessary.
## References/Support links
I recomend you to see the [reference page of OpenMV](https://docs.openmv.io/openmvcam/quickref.html), you can find it wevery thing about the cam