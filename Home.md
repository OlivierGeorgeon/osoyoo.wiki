# Setup the environment

## Install Aduino IDE

## Install Pycharm

## Clone the project 

# Install the Arduino libraries

## WifiEsp-master

Downloade the zip file: [WiFiEsp-master.zip](https://osoyoo.com/driver/mecanum_metal_chassis/for_mega2560/WiFiEsp-master.zip).

I learned to use it from [Osoyoo Omni-wheel robot car lesson 5](https://osoyoo.com/2019/11/08/omni-direction-mecanum-wheel-robot-car-kit-v1-lesson-5-wifi-control-robot-car/). 

## Servo

## HC-SR04

## MPU6050

After looking at a few alternatives, I chose the one provided with my [Arduino kit by Elegoo](https://www.elegoo.com/collections/mega-2560-starter-kits/products/elegoo-mega-2560-the-most-complete-starter-kit).

I Downloaded if from [arduino-kits-support-files](https://www.elegoo.com/pages/arduino-kits-support-files). Choose file 
[Mega_2560_The_Most_Complete_Starter_Kit](http://69.195.111.207/tutorial-download/?t=Mega_2560_The_Most_Complete_Starter_Kit). It contains the whole pedagogicial material. 

It comes from https://github.com/jarzebski/Arduino-MPU6050 so it can also be downloaded from there. 

## Aduino_JSON

Install from the library manager:
![Install_Arduino_json](https://user-images.githubusercontent.com/11695651/125329184-7891c600-e345-11eb-857b-185678f818ce.PNG)

# Local parameters

## Wifi 

Let the robot connect as a station to your own wifi: 

In the `osoyoo_car_enacter` folder, next to the `osoyoo_car_enacter.ino` file, create the file `arduino_secrets.h` containing the lines:

```
#define SECRET_WIFI_TYPE "STA"
#define SECRET_SSID "<your wifi SSID>"
#define SECRET_PASS "<your password>"
```

Alternatively, let the robot be an access point of its own: 

```
#define SECRET_WIFI_TYPE "AP"
```
