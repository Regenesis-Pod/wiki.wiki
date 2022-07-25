#### Description
The content below shows the steps to integrate interaction with IoT modules into the application that animate RGB brightness (lighting module) order that can sync with In Session Animation

#### LED Colour & Intensity Control
Lighting module is fully controled by Manual Controll Hardware but it just receive signal from AppUI.

* **A1:** User adjust light color & intensity by manual control. Behind the scene, the manual control will publish 2 topics _"<prefix>/mod_control/color_hex"_ and _"<prefix>/mod_control/color_level"_ to MQTT (MiniPC)

* **A2:** These topics will be blocked in lighting module (handle by Fahmy) because we want to control it by AppUI

* **A3, B1, B2:** The App UI will subscribe these topics as well and publish it again to MQTT that lighting module subscribe it

#### Animate RGB Brightness Level
* In session, RGB Brightness will be reflected by animation per frame. Currently, the animation have 30 frames per second. Each frame will map with RGB intensity level, App UI will publish topic "<prefix>/mod_lighting/rgb/animate" every frame to sync the brightness

#### Diagram
* PDF Version: https://drive.google.com/file/d/1tV1w-Gw9iub8Fhr2MtaU6MVLeZa5XHxC/view?usp=sharing

![Animate RGB Brightness Level drawio](https://user-images.githubusercontent.com/22916718/180697147-8c4e7bfd-30eb-46cb-ab63-614f1bed5484.png)








