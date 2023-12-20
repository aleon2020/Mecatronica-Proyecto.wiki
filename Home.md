## 1. Introduction

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/Functionality%20tests%20and%20GIFs/Landspeeder%20Portada.gif?raw=true/">
</p>

**Landspeeder** is a project carried out for the Mechatronics subject in the fourth year of the Robotics Software Engineering degree. The main objective of this project is to create a radio-controlled vehicle capable of simulating that it´s floating while moving using a propeller located in its center that inflates a small bag located at the bottom of the vehicle, which generates this buoyancy effect.

From the beginning, we both agreed on the idea of ​​building a vehicle, but since the term 'vehicle' could be expanded into many fields, we had to be more specific:

### 1.1 First idea: Autonomous car

Firstly, we proposed as an idea the construction of an autonomous vehicle, which was capable of moving freely without any external agent having to act on it, and which also had the ability to avoid any obstacle that was placed in its path.

This idea was discarded in the first weeks of the course when we understood the complexity of the software that this type of system had, since we realized that the obstacle avoidance part always required a prior mapping of the room/place in which it was located, something that we consider quite complicated in terms of implementation.

### 1.2 Second idea: Mobile / Wheeled cannon

Once the idea of ​​the autonomous car was discarded, we changed the 'autonomous' concept to 'radio control', where the idea of ​​building a vehicle remained intact, with the only change that we had to be the ones who could drive it.

Since the idea of ​​making a radio-controlled car was quite basic, we thought of making a base with four wheels, and on it, placing a cannon that could shoot light objects using a system of springs placed inside it. This idea was very nice in our head, but when trying to see how we could create the entire system regarding launching objects from the cannon, we discarded it.

### 1.3 Third idea: Hovercraft

And finally, the concept with which we finally decided to carry out our project is a 'hovercraft'.

Starting from the idea of ​​a basic radio-controlled robot, we decided to replace some parts to make it different:

- A radio-controlled car moves using motors that turn its wheels, so we change the function of the motor to supply power to a propeller located in the central part of the vehicle so that it can ascend and not navigate at ground level.

- And the second and last change we made were the wheels, which were replaced by a bag located at the bottom of the vehicle, which simulates that the structure of the vehicle is floating.

To do this, we took as inspiration the name and design of Luke Skywalker's Landspeeder, which appears in episode IV of the Star Wars saga.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/Functionality%20tests%20and%20GIFs/Landspeeder%20Star%20Wars.gif?raw=true/">
</p>

Geek fact: This vehicle is the one used by Luke Skywalker, Obi Wan Kenobi and C-3P0 to go to Moss Eisley's cantina on Tatooine, where they meet Han Solo and Chewbacca to ask them for transportation so they can rescue Princess Leia.

## 2. Materials

Below is a table corresponding to each and every one of the materials used to carry out our project, as well as a brief description of each of them:

|Material                            |Description                                     |Price |
|------------------------------------|------------------------------------------------|------|         
|Foam board                          |Hovercraft structure                            |X €   |
|Brushless motors                    |Acceleration main thruster (2 units)            |X €   |
|Brushless ESC motor speed controller|Control brushless motors                        |X €   |
|Fly-Sky remote control transmitter  |Control the hovercraft                          |X €   |
|FS-iA6 receiver                     |Remote receiver (6 channels and 2,4 GHz)        |X €   |
|Arduino UNO                         |Microcontroller                                 |X €   |
|Battery                             |Provides power to the system (15 V and 1300 mAh)|X €   |
|Total Price                         |                                                |X €   |

IMPORTANT: The price of the materials is indicative, you are free to obtain the materials in the way you think best.

## 3. Theoretical operation

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-Proyecto/assets/98589920/596a6077-07cc-4f17-8814-d40506a08438?raw=true/">
</p>



 
The hovercraft is a vehicle capable of supporting itself on a regular surface without being in contact with it itself.
The hovercraft has two separate engines:
- One in charge of support
- Anotherin charge of propulsion.

Lift: The central engine is responsible for generating a downward jet of air that produces upward resistance (action and reaction) and generates a type of air cushion between the ground and the vehicle. This mattress supports the weight of the vehicle and acts as a shock absorber. The air passes over a skirt at the edges that helps stop pressurized air from escaping. This skirt serves to hermetically close the hovercraft and also allows it to adapt to somewhat more irregular terrain, as well as providing stability and maneuverability.

Propulsion: The motor located at the rear of the hovercraft generates a horizontal jet of air that generates a force that propels the vehicle forward. Subsequently, to control the direction of air flow, a spoiler is placed behind the engine and depending on its inclination, the vehicle rotates in that direction.

![aleron](https://github.com/aleon2020/Mecatronica-Proyecto/assets/98589920/2329f50b-323b-49f9-9e0c-13f6d6ead7e3)


## 4.Mechanical design

The mechanical design of our vehicle consists of 3 large blocks:

### 4.1 Bases

The bases form the main structure of the hovercraft. For our model we have used three different bases:

The upper base is responsible for holding the entire wiring system used, in addition to the aileron located at the rear of it. This base has a large hole in its center, which is used to place the cylinder and its lid, and which, in turn, houses inside the propeller responsible for inflating the bag placed at the bottom, and thus generating the effect of desired buoyancy.

The base (or intermediate base) is located inside the bag and its function is to close the bag so that air does not escape anywhere other than the holes in the lower base.

Finally, the lower base is located at the bottom, attached to the intermediate base and the bag. This base has 3 much smaller holes compared to the one on the upper base, which are responsible for releasing the air once the bag has been completely filled. This is done due to principles of lift, since once the bag has been completely filled, by releasing the air that the propeller continues to produce from below, it prevents the bag from exploding and generates better movement of the vehicle.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/Inkscape%20wiki%20images/Dimensiones%20Bases.png?raw=true/">
</p>

<p align="center">
  <img width="280" height="200" src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/FreeCAD%20wiki%20images/Imagen%20Base%20Superior%20FreeCAD.png?raw=true/">
  <img width="280" height="200" src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/FreeCAD%20wiki%20images/Imagen%20Base%20FreeCAD.png?raw=true/">
  <img width="280" height="200" src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/FreeCAD%20wiki%20images/Imagen%20Base%20Inferior%20FreeCAD.png?raw=true/">
</p>

### 4.2 Ailerons

The aileron is located at the rear of the upper base. This, in addition to being designed to give a more aesthetic touch to the hovercraft, has the function of balancing it while its in motion, achieving greater stabilization in turns and in any other movement that is going to be performed.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/Inkscape%20wiki%20images/Dimensiones%20Alerones.png?raw=true/">
</p>

<p align="center">
  <img width="280" height="200" src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/FreeCAD%20wiki%20images/Imagen%20Plano%20Primario%20FreeCAD.png?raw=true/">
  <img width="280" height="200" src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/FreeCAD%20wiki%20images/Imagen%20Plano%20Secundario%20FreeCAD.png?raw=true/">
  <img width="280" height="200" src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/FreeCAD%20wiki%20images/Imagen%20Placa%20Final%20FreeCAD.png?raw=true/">
</p>

### 4.3 Cylinders

This cylinder and its cover are located in the upper central part of the hovercraft. 

The interior of the cylinder is reserved for the propeller that provides propulsion, and the cover is located just below the cylinder and contained in the hole in the upper base, which causes the air generated by the propeller to enter through the openings in the cylinder and inflate the bag which simulates that the vehicle is floating.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/Inkscape%20wiki%20images/Dimensiones%20Cilindros.png?raw=true/">
</p>

<p align="center">
  <img width="280" height="200" src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/FreeCAD%20wiki%20images/Imagen%20Cilindro%20FreeCAD.png?raw=true/">
  <img width="280" height="200" src="https://github.com/aleon2020/Mecatronica-Proyecto/blob/main/media/FreeCAD%20wiki%20images/Imagen%20Tapa%20Cilindro%20FreeCAD.png?raw=true/">
</p>

## 5. Electric design
![bitmap](https://github.com/aleon2020/Mecatronica-Proyecto/assets/98589920/1d35097b-7576-4206-8255-ab03c7aaa3d9)

This will be the hovercraft connection diagram. It is important to highlight.
- Since we only have one battery, since the vehicle does not support much weight, we make a parallel connection to the motor controllers. The voltage will be the same but the intensity will be half, therefore the power will be half.
- We have 2 three-phase brushless motors (used in drones or RC vehicles) they have 3 pins (one for each phase) that will be connected directly to the ESC controller. The ESC controller will be responsible for controlling the speed of the motor, since the motor is alternating current. This also has 3 pins. Two will be connected to the power supply and supply power to the motor, and the third to a corresponding channel on the receiver.
- The FS-IA6B receiver has 6 channels and one power channel:
    - The VCC channel is to supply power to the receiver itself and is not required for its operation, since the power from the connected motors will already provide the power it needs.
    - Channel 3 will be connected to the lift motor and will be controlled by raising and lowering the left joystick.
    - Channel 2 will be connected to the propulsion motor and will be controlled with the right joystick when raising and lowering.
    - Channel 1 will be connected to the servo and controlled with the right joystick when moving from left to right.

![canales](https://github.com/aleon2020/Mecatronica-Proyecto/assets/98589920/fe833839-f6e6-420e-81a7-9443fd5907fc)

## 6. Software design

"DESCRIPCIÓN"

"SNIPPETS DE CÓDIGO IMPORTANTES"

## 7. Functionality tests

Below are several videos referring to different tests carried out throughout the construction of our project, from initial operating tests to a demo of the complete vehicle already in operation:

### 6.1 Propulsion test

https://github.com/aleon2020/Mecatronica-Proyecto/assets/90764564/d1d007a0-1ed6-42dc-8d24-751b28baead0

...

## Authors

[Santiago Fenés Guardia](https://github.com/santtfg)

[Jorge Rando Hernández](https://github.com/jorgerando)

[Alberto León Luengo](https://github.com/aleon2020)