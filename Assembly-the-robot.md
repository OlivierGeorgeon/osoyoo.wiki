# Assembly the robot

Follow the instructions provided by OSOYOO: 

https://osoyoo.com/2019/11/08/omni-direction-mecanum-wheel-robotic-kit-v1/

# Modify some wiring

We have modified some wiring from the original osoyoo robot as listed in Table 1.

Table 1: Wiring modification
|Original |Modified ||
|---|---|---|
|5|23| Rear  Right Motor direction pin 1|
|6|25| Rear  Right Motor direction pin 2|
|13|6|Head servo pin|

Pins 5 and 6 were moved to 23 and 25 because they don't need the PWM functionality. Make sure the file `Robot_define.h` is configured accordingly.

Pin 13 was moved to pin 6 to avoid the head jittering when downloading the sketch. Make sure the `ROBOT_SERVO_PIN` is configured accordingly in file `Robot_define.h`.

# Connect the imu card

I used the diagram provided with the ELEGOO Toolkit manual 

![Cablage_GY521-MPU6050](https://user-images.githubusercontent.com/11695651/139856040-cc38e352-97ca-4730-ab1b-7e7a426d29b7.PNG)

Figure 1: wiring diagram of GY521 imu

![Osoyoo_imu](https://user-images.githubusercontent.com/11695651/139856552-dfba9e76-688f-431d-bcc9-24b77fa530ab.jpg)

Figure 2: Photo of the GY521 on the OSOYOO Robot with its pins soldered downwards

![IMG-7160](https://user-images.githubusercontent.com/11695651/139857630-5b6ecc11-9203-4616-9dc1-58d508643d58.jpg)
Figure 3: Photo of the GY-86 on the OSOYOO Robot with its pins soldered upwards

# Change the servo

The servo `LACC200610` provided by Osoyoo was jittering when the wheels were moving. I replaced it with the `SG90` servo from my Elegoo kit. (This happened to two out of our three robots)

# Connect the color sensor

Use the "long" two-hole version of the TCS34725. It has two LEDs, and the holes miraculously match holes on the robot platform (Figure 4).
Wire it to the Arduino MEGA according to Table 2. 
Use PINs 20 and 21 for SDA and SCL because the other SDA and SCL PINs are used for the IMU. They are the same. 
For the power line, I used the 3v yellow PINs on the Wifi Shield. 
Alternatively, the VIN PIN can be connected to a 5V PIN (red).

![IMG_8115](https://user-images.githubusercontent.com/11695651/229270982-c6d02f3a-db68-4b3a-a110-0910c88de84a.JPG)
Figure 4: TCS34725 mounted on two 40 mm pillars between the front wheel motors

![IMG_8111](https://user-images.githubusercontent.com/11695651/229271282-8f59b321-83d1-41a0-b1b4-20df9120ef7a.JPG)
Figure 5: TCS34725 to Arduino MEGA wiring

Table 2: PIN connection
|TCS34725 |MEGA2560 ||
|---|---|---|
|3v3|3v| On the Wifi Shield, yellow slots|
|GND|GND| On the Wifi Shield, black|
|SDA|SDA 20| |
|SCL|SCL 21| |
|LED|53|Digital output|

More information on the [TCS34725 adafruit webpage](https://learn.adafruit.com/adafruit-color-sensors/overview).

# The emotion LED

Install a common cathode rgb led as shown in Figure 5. 

![IMG_8684](https://github.com/OlivierGeorgeon/osoyoo/assets/11695651/e21755d3-1f04-483c-b324-0aba3f3e01e3)
Figure 5: The common cathode rgb led on pins 2, 3, 5, and its cathode connected to the ground via a 10kΩ resistor.