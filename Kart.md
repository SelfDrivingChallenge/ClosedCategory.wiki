The go-kart consists of various components. Apart from the chassis and body, the sensors and actuators equipped are the most important and relevant for the Self Driving Challenge. Like road vehicles such as cars, trucks and motorbikes, the kart has one or more ECU's which communicate with various connected devices over a CAN-bus. The three most important devices for controlling the vehicle are the brakes, the engine and the steering. Where these would normally be controlled by human interface devices such as a steering wheel and pedals, they have been replaced with electronically controllable actuators, such as a servo motor for steering and a linear actuator for braking.

# Setup

Below is a schematic overview of the three main actuators on the kart and the way they're connected to other components.
::: mermaid
graph TD
NUC{{Intel NUC}}
USBCan[USB CAN-Adapter]

    Cam1[Left Camera]
    Cam2[Front Camera]
    Cam3[Right Camera]

    Controller[XBox Controller]

    LIDAR[Front LiDAR]

    CanAdapter[CAN-Bus]
    style CanAdapter opacity:0

    MotorECU[Motor ECU]
    MotorController[Motor Controller]
    MotorDevice[Electric Motor]

    BrakeECU[Brake ECU]
    BrakeController[Actuator Driver]
    BrakeDevice[Linear Actuator]

    SteerECU[Steering ECU]
    SteerController[Servo Motor Driver]
    SteerDevice[Servomotor]

    SteerSensorECU[Steering Sensor ECU]

    SpeedSensorECU[Speed Sensor ECU]
    SpeedSensor[Hall-effect Sensor]

    CanAdapter === MotorECU
    CanAdapter === BrakeECU
    CanAdapter === SteerECU
    CanAdapter === SteerSensorECU
    CanAdapter === SpeedSensorECU
    USBCan === CanAdapter

    subgraph Kart brain


        Cam1 -.- NUC
        Cam2 -.- NUC
        Cam3 -.- NUC

        NUC -.- Controller
        NUC -.- USBCan
        NUC -.- LIDAR
    end

    subgraph Motor
        MotorECU -.- MotorController
        MotorController -.- MotorDevice
        SpeedSensorECU -.- SpeedSensor
    end

    subgraph Braking
        BrakeECU -.- BrakeController
        BrakeController -.- BrakeDevice
    end

    subgraph Steering
        SteerECU -.- SteerController
        SteerController -.- SteerDevice
        SteerSensorECU
    end

:::

> A solid line depicts the CAN-bus where a dotted line depicts other connections and protocols.

## Kart Brain

An Intel NUC is the brain of the kart. This computer, running Linux Ubuntu, is connected to the CAN-bus, LiDAR and camera's, and will be used to do all the realtime processing required to enable the kart to drive autonomously. See the '[Computer](Kart/Computer)' page for more information.

## Actuators

### Motor

The kart is equipped with a 3.5 kW electric motor. See the '[Motor](Kart/Motor)' and the '[Speed Sensor](Kart/Speed-Sensor)' pages for more information.

### Braking

The kart is equipped with a linear actuator for braking. See the '[Braking](Kart/Brake)' page for more information.

### Steering

The kart is equipped with a servo motor for steering. See the '[Steering](Kart/Steer)' page for more information.

## Sensors

### Cameras

The kart is equipped with three cameras, facing forward, to the left and to the right. See the '[Cameras](Kart/Cameras)' page for more information.

### LiDAR

The kart is equipped with a LiDAR sensor, which is used to measure the distance to objects around the kart. See the '[LiDAR](Kart/LiDAR)' page for more information.

# Manual control

The kart can be controlled manually by using an Xbox controller connected to a NUC. A background service is installed on the NUCs that'll listen for USB-connected Xbox controller input, and drive the kart appropiately.

Using the A-button, the manual control can be toggled on and off. Using the B-button, the kart can be set to drive forward, after which you can use the right trigger to control throttle, and the left trigger can be used to apply the brakes.

## Working with the kart

### Starting the kart

To start the kart, there is a simple start-up sequence which needs to be followed. The sequence is as follows:

1. Connect the left and right battery modules using the plastic connectors (blue and yellow).
2. Pull or turn the red switch on the back of the kart to the "on" position.
3. Start repeatedly pressing the "mode 1" button on the speed controller, until you hear a total of two clicks. (These are [contactors](https://en.wikipedia.org/wiki/Contactor) closing.)
4. Verify if the [Steering Servo Motor Driver](Kart/Steer) does not show 'ERR' on the display. If this happens, press the stop switch and then continue from step 2.

The kart should now be 'on' and idle. You can now send CAN messages to the kart from your NUC to control it.

### Controller bindings

Your NUC is equipped with a service that will listen to controller input, and send the appropriate CAN messages to the kart. This enables you to control the kart manually.

The kart can be manually controlled using the following controller bindings:

_You may need to hold some buttons pressed for a short while._

| Input                      | Type   | Action                                                                                                                                                                                                                     |
| -------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Left joystick (horizontal) | Analog | Steering                                                                                                                                                                                                                   |
| Left trigger               | Analog | Brake                                                                                                                                                                                                                      |
| Right trigger              | Analog | Throttle                                                                                                                                                                                                                   |
| A-button                   | Binary | 1 long press to setup controller.<br>&nbsp;&nbsp;&nbsp;&nbsp;(vibration: long)<br> 3 short presses to enable or disable controller. <br>&nbsp;&nbsp;&nbsp;&nbsp;(vibration: long = activated, 3 times short = deactivated) |
| B-button                   | Binary | Set "gear" to forward                                                                                                                                                                                                      |
| X-button                   | Binary | Set "gear" to reverse                                                                                                                                                                                                      |
| Y-button                   | Binary | Set "gear" to neutral                                                                                                                                                                                                      |
