The go-kart consists of various components. Apart from the chassis and body, the sensors and actuators equipped are the most important and relevant for the Self Driving Challenge. Like road vehicles such as cars, trucks and motorbikes, the kart has one or more ECU's which communicate with various connected devices over a CAN-bus. The three most important devices for controlling the vehicle are the brakes, the engine and the steering. Where these would normally be controlled by human interface devices such as a steering wheel and pedals, they have been replaced with electronically controllable actuators, such as a servo motor for steering and a linear actuator for braking.

# Setup

Below is a schematic overview of the three main actuators on the kart and the way they're connected to other components.

```mermaid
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

```

> A solid line depicts the CAN-bus where a dotted line depicts other connections and protocols.

## Kart Brain

An Intel NUC is the brain of the kart. This computer, running Linux Ubuntu, is connected to the CAN-bus, LiDAR and camera's, and will be used to do all the realtime processing required to enable the kart to drive autonomously. See the '[Computer](Kart/Computer)' page for more information.

## Actuators

### Motor

The kart is equipped with a 3.5 kW electric motor. See the '[Motor](Kart#Motor)' and the '[Speed Sensor](Kart#Speed-Sensor)' pages for more information.

### Braking

The kart is equipped with a linear actuator for braking. See the '[Braking](Kart#Brake)' page for more information.

### Steering

The kart is equipped with a servo motor for steering. See the '[Steering](Kart#Steer)' page for more information.

## Sensors

### Cameras

The kart is equipped with three cameras, facing forward, to the left and to the right. See the '[Cameras](Kart#Cameras)' page for more information.

### LiDAR

The kart is equipped with a LiDAR sensor, which is used to measure the distance to objects around the kart. See the '[LiDAR](Kart#LiDAR)' page for more information.

# Manual control

The kart can be controlled manually by using an Xbox controller connected to a NUC. A background service is installed on the NUCs that'll listen for USB-connected Xbox controller input, and drive the kart appropiately.

Using the A-button, the manual control can be toggled on and off. Using the B-button, the kart can be set to drive forward, after which you can use the right trigger to control throttle, and the left trigger can be used to apply the brakes.

## Working with the kart

### Starting the kart

To start the kart, there is a simple start-up sequence which needs to be followed. The sequence is as follows:

1. Connect the left and right battery modules using the plastic connectors (blue and yellow).
2. Pull or turn the red switch on the back of the kart to the "on" position.
3. Start repeatedly pressing the "mode 1" button on the speed controller, until you hear a total of two clicks. (These are [contactors](https://en.wikipedia.org/wiki/Contactor) closing.)
4. Verify if the [Steering Servo Motor Driver](Kart#Steer) does not show 'ERR' on the display. If this happens, press the stop switch and then continue from step 2.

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

---

# Brake

The brake actuator is a linear actuator which is connected to the brake line, replacing the brake pedal.

The brake controller is a proportional controller, which means that it can be controlled to apply any amount of brake between 0 and 100% of its defined maximum extension length.

## Emergency braking

To allow for remote braking using the remote emergency stop, the brake and its ECU are powered from the same power circuit as the computer, rather than from the driveline power circuit. The brake ECU has been programmed to fully extend when it does not detect the presence of the steering angle sensor. This means that when the Computer / brake power circuit is turned on and the driveline power turned off, the kart will automatically engage the brake.

## Interfacing

The Brake ECU listens for input and sends feedback on the CAN-bus. The CAN-bus is a serial bus which is used to communicate between the ECU and the other components. The ECU is connected to the CAN-bus using a CAN-bus transceiver, and the kart-computer can communicate with the ECU using a CAN-bus interface.

```mermaid
graph TD
NUC{{Intel NUC}}
USBCan[USB CAN-Adapter]

    CanAdapter[CAN-Bus]
    style CanAdapter opacity:0


    BrakeECU[Brake ECU]
    BrakeController[Actuator Driver]
    BrakeDevice[Linear Actuator]


    CanAdapter === BrakeECU
    USBCan === CanAdapter

    subgraph Kart brain
        NUC -.- USBCan
    end

    subgraph Braking
        BrakeECU -.- BrakeController
        BrakeController -.- BrakeDevice
    end

```

## Control

The [CAN-message](https://en.wikipedia.org/wiki/CAN_bus#Base_frame_format) used to control the brake output is structured as follows:
| **Packet-part:** | ID | DLC | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 | Byte 8 |
| ---------------: | ---------: | ---------------: | :--------------: | :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| **Description:** | Identifier | Data length code | Brake percentage | - | | | | | | |
| **Type:** | | | byte | - | | | | | | |
| **Value(s):** | `0x110` | `8` | `0` to `100` | - | | | | | | |
| **Example:** | `0x110` | `0x8` | `80` | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` |

The brake value (byte 1) can be any value between 0 and 100, and represents the percentage of the maximum brake force.

## Feedback

The [CAN-message](https://en.wikipedia.org/wiki/CAN_bus#Base_frame_format) used to receive feedback from the brake is structured as follows:
| **Packet-part:** | ID | DLC | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 | Byte 8 |
| ---------------: | ---------: | ---------------: | :-------------------------: | :-------------------------: | :------------------------: | :------------------------: | :---------------------------------: | :----------: | :---------------------------: | :----: |
| **Description:** | Identifier | Data length code | Current potentiometer value | Current potentiometer value | Target potentiometer value | Target potentiometer value | Direction | Speed | Error | - |
| **Type:** | | | 16-bit number (byte 1) | 16-bit number (byte 2) | 16-bit number (byte 1) | 16-bit number (byte 2) | bool | byte | bool | - |
| **Value(s):** | `0x710` | `8` | `0` to `255` | `0` to `255` | `0` to `255` | `0` to `255` | `0` (retracting)<br>`1` (extending) | `0` to `255` | `0` (no error)<br>`1` (error) | - |
| **Example:** | `0x710` | `0x8` | `0x01` | `0x04` | `0x07` | `0x69` | `0x01` | `0x23` | `0x00` | `0x00` |

The potentiometer can be used to determine current state of the actuator (how far it has extended).
The potentiometer values are encoded as byte arrays (most significant bit first).
For example, `0x01`,`0x04` is equal to `0x0100 + 0x04 = 0x0104 = 260 (decimal)`.

The direction is binary (0 = retract, 1 = extend).
The speed indicates the rate of retraction / extension.
Error indicates that the potentiometer has an abnormal value (0). If error is 1, the brake won't move.

## Properties

### Pictures

| Brake Actuator                                                                                                                  | Brake Disc                                                                                                              | Brake Actuator Label                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| ![Brake Actuator](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Brake-Actuator-3.jpg) | ![Brake Disc](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Brake-Disc-1.jpg) | ![Brake Actuator Label](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Brake-Actuator-2.jpg) |

### Specifications

| Brand       | SKF                           |
| ----------- | ----------------------------- |
| Model       | CAHB-10-B2A-050192-AAAAPA-000 |
| Part Number | M0180031                      |
| Input       | 24 Volt DC                    |
| Rated Load  | 240 Newton                    |
| Rated Power | 4.0A Max.                     |

---

# Camera

The kart is equipped with three camera's, which are regular USB-Webcams with autofocus and a Full-HD resolution at 60 frames per second. At least one camera is front-mounted. The camera's are connected to the NUC via USB, and can be used for image processing and object detection.

Previous editions of the Self Driving Challenge relied solely on one front-mounted camera.

The camera's are connected to the NUC with USB.

```mermaid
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

    USBCan === CanAdapter

    subgraph Kart brain


        Cam1 -.- NUC
        Cam2 -.- NUC
        Cam3 -.- NUC

        NUC -.- Controller
        NUC -.- USBCan
        NUC -.- LIDAR
    end

```

> A solid line depicts the CAN-bus where a dotted line depicts other connections and protocols.

## Properties

### Pictures

| Logitech StreamCam                                                                                              | Triple Camera Setup on Kart                                                                                               |
| --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| ![Camera](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Webcam-1.jpg) | ![Camera Setup](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Camera-Setup.jpg) |

### Camera specifications

| Brand        | Logitech         |
| ------------ | ---------------- |
| Model        | StreamCam        |
| Resolutiom   | 1920x1080        |
| Frequency    | 60 fps           |
| Lens         | 78°              |
| F-Stop       | 2.0              |
| Autofocus    | 10 cm - infinity |
| Focal Length | 3.6 mm           |
| Connection   | USB-C 3.1        |

---

# Computer

The Intel NUC is the main computer of the kart. It is a small computer with a quite powerful CPU, which is used to run the software that controls the kart. The NUC is connected to all the sensors and actuators via the CAN-Bus and USB-ports, as seen in the diagram below.

```mermaid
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

    USBCan === CanAdapter

    subgraph Kart brain


        Cam1 -.- NUC
        Cam2 -.- NUC
        Cam3 -.- NUC

        NUC -.- Controller
        NUC -.- USBCan
        NUC -.- LIDAR
    end

```

> A solid line depicts the CAN-bus where a dotted line depicts other connections and protocols.

## Properties

### Pictures

| Intel NUC (front)                                                                                               | Intel NUC (back)                                                                                                |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| ![Intel NUC](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/NUC-2.jpg) | ![Intel NUC](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/NUC-3.jpg) |

### NUC specifications

| Brand                | Intel                                                       |
| -------------------- | ----------------------------------------------------------- |
| Model                | NUC11PABi5                                                  |
| Processor            | Intel® Core™ i5-1135G7 Processor (8M Cache, up to 4.20 GHz) |
| RAM                  | 16 GB                                                       |
| Storage              | 512 GB (or similar)                                         |
| Input voltage        | 19 V                                                        |
| Thermal Design Power | 40 Watt                                                     |

### NUC connections

| Brand              | Intel           |
| ------------------ | --------------- |
| USB-A              | 3 (10GBps)      |
| USB-C              | 2 (Thunderbolt) |
| HDMI               | 1               |
| DisplayPort        | 1 (mini)        |
| RJ45 LAN           | 1               |
| DC Port            | 1               |
| 3.5mm Audio in/out | 1               |

---

# LiDAR

RPLIDAR A1 is a low cost 360° 2D laser scanner (LIDAR) solution developed by SLAMTEC. The system can perform 360° scan within a range of 6 meter. The produced 2D point cloud data can be used in mapping, localization and object/environment modeling. RPLIDAR A1’s scanning frequency reached 5.5 hz when sampling 360 points each round. And it can be configured up to 10 hz maximum. RPLIDAR A1 is basically a laser triangulation measurement system.

![LiDAR Visualisation](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/LiDAR-4.jpg)

As you can see in the picture above, the LiDAR casts rays which bounce off objects in the environment. The LiDAR then measures the time it takes for the rays to bounce back to the LiDAR. This time is used to calculate the distance to the object. The LiDAR then repeats this process for every angle, and thus creates a 360° scan of the environment.

The LiDAR is connected to the NUC with USB.

```mermaid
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

    USBCan === CanAdapter

    subgraph Kart brain


        Cam1 -.- NUC
        Cam2 -.- NUC
        Cam3 -.- NUC

        NUC -.- Controller
        NUC -.- USBCan
        NUC -.- LIDAR
    end

```

> A solid line depicts the CAN-bus where a dotted line depicts other connections and protocols.

## Mount

The LiDAR is mounted on the front of the kart, above and slightly behind the front bumper. The LiDAR is mounted on a 3D printed bracket, which is attached to the kart with screws. This enables a near-360° view of the environment, as it's only obstructed by the frame and chair of the kart behind itself.

The LiDAR is connected to the NUC with USB, using serial port (UART) communication. The LiDAR also draws its power from this USB port.

## Datasheet

The datasheet of the RPLIDAR A1M8 contains an excellent introduction to the LiDAR and its specifications. To get started with controlling and reading data from the LiDAR, see the pdf file **📃 [rplidar-a1m8-datasheet-1.pdf](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.documents/rplidar-a1m8-datasheet-1.pdf)**.

## Specifications

### Pictures

| LiDAR Module                                                                                                       | LiDAR Module mounted on kart (side view)                                                                                             | LiDAR Module mounted on kart (front view)                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| ![LiDAR Module](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/LiDAR.jpg) | ![LiDAR Module mounted on kart](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/LiDAR-2.jpg) | ![LiDAR Module mounted on kart](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/LiDAR-3.jpg) |

### LiDAR specifications

| Brand            | SLAMTEC                       |
| ---------------- | ----------------------------- |
| Model            | RPLIDAR A1M8                  |
| Range            | 0.15 - 6.00 m                 |
| Angle            | 0° - 360°                     |
| Scan rate        | 5.5 Hz (rotations per second) |
| Sample frequency | >2000                         |
| Laser wavelength | 775 - 795 nm                  |
| Laser power      | 0.5 mW                        |
| Pulse length     | 110 µs                        |

---

# Motor

The electric motor is a 48V DC motor with a peak output of 3.5 kW or 4.7 horsepower. It is controlled by an integrated motor controller, which in turn is connected to the ECU.

The electric motor controller is a continuous-speed controller, which means that it can be controlled to run at any speed between 0 and 100% of its maximum speed, and it will adjust its output power accordingly to reach the given speed. The kart is equipped with a little remote control which can be used to set the maximum speed.

If you apply the [brakes](Brake.md), the motor will automatically switch to neutral. New throttle requests will be ignored until you stop braking (brake = 0%).

Because the brake will automatically engage when the steering angle sensor is no longer detected, the motor ECU will automatically switch to neutral if it does no longer detect the steering angle sensor. This will prevent the motor from attempting to accelerate with the brakes engaged. This behaviour should only occur in case of hardware failure.

The kart is also equipped with a [speed sensor](./Speed-Sensor.md) which is connected to the CAN-bus. The speed sensor measures the actual speed of the kart.

## Interfacing

The Motor ECU listens for input and sends feedback on the CAN-bus. The CAN-bus is a serial bus which is used to communicate between the ECU and the other components. The ECU is connected to the CAN-bus using a CAN-bus transceiver, and the kart-computer can communicate with the ECU using a CAN-bus interface.

```mermaid
graph TD
NUC{{Intel NUC}}
USBCan[USB CAN-Adapter]

    CanAdapter[CAN-Bus]
    style CanAdapter opacity:0

    MotorECU[Motor ECU]
    MotorController[Motor Controller]
    MotorDevice[Electric Motor]

    SpeedSensorECU[Speed Sensor ECU]
    SpeedSensor[Hall-effect Sensor]

    CanAdapter === MotorECU
    CanAdapter === SpeedSensorECU
    USBCan === CanAdapter

    subgraph Kart brain
        NUC -.- USBCan
    end

    subgraph Motor
        MotorECU -.- MotorController
        MotorController -.- MotorDevice
        SpeedSensorECU -.- SpeedSensor
    end

```

> A solid line depicts the CAN-bus where a dotted line depicts other connections and protocols.

### Control

The [CAN-message](https://en.wikipedia.org/wiki/CAN_bus#Base_frame_format) used to control the motor output is structured as follows:
| **Packet-part:** | ID | DLC | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 | Byte 8 |
| ---------------: | ---------: | ---------------: | :-----------------: | :----: | :----------------------------------------------: | :----: | :----: | :----: | :----: | :----: |
| **Description:** | Identifier | Data length code | Throttle percentage | - | Gear | - | | | | |
| **Type:** | | | byte | - | byte | - | | | | |
| **Value(s):** | `0x330` | `8` | `0` to `100` | - | `0` (neutral)<br>`1` (forwards)<br>`2` (reverse) | - | | | | |
| **Example:** | `0x330` | `0x8` | `0x80` | `0x00` | `0x01` | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` |

The throttle value (byte 1) can be any value between 0 and 100, and represents the percentage of the maximum speed.
The gear value (byte 3) can be 0 (neutral), 1 (forwards) or 2 (reverse). If this byte has an invalid value (>= 3), the entire message will be ignored.

### Feedback

The [CAN-message](https://en.wikipedia.org/wiki/CAN_bus#Base_frame_format) used to receive feedback from the motor is structured as follows:
| **Packet-part:** | ID | DLC | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 | Byte 8 |
| ---------------: | ---------: | ---------------: | :-----------------------: | :--------------------------------: | :----------------------------------------------: | :----: | :----: | :----: | :----: | :----: |
| **Description:** | Identifier | Data length code | Internal throttle voltage | Braking | Current gear | Idle | | | | |
| **Type:** | | | byte | bool | byte | bool | | | | |
| **Value(s):** | `0x730` | `8` | `0` to `255` | `0` (not braking)<br>`1` (braking) | `0` (neutral)<br>`1` (forwards)<br>`2` (reverse) | `0` (active)<br>`1` (idle) | | | | |
| **Example:** | `0x730` | `0x8` | `0xF1` | `0x00` | `0x01` | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` |

The internal throttle value is a value between 0 and 255 indicating the voltage applied by the DAC.  
Braking is an indicator that turns on when the [brake](Brake.md) is applied. If this value is 1 you cannot switch gears or apply throttle.  
Gear is a feedback signal of the current gear.  
Idle is a boolean indicating that the ECU has put the motor in neutral because no CAN messages with id 0x330 have been received in the past 200 ms.

Furthermore, the kart is equipped with a [speed sensor](./Speed-Sensor.md) which is connected to the CAN-bus. The speed sensor measures the actual speed of the kart.

## Properties

A list of properties of the motor setup can be found below.

### Pictures

| Electric Motor                                                                                                                  | Electric Motor Label                                                                                                            | Electric Motor                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| ![Electric Motor](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Electric-Motor-4.jpg) | ![Electric Motor](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Electric-Motor-3.jpg) | ![Electric Motor](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Electric-Motor-2.jpg) |

### Speed modi

The following speed modes are available:

- Mode 1: Maximum approximately 5 km/h
- Mode 2: Maximum approximately 15 km/h
- Mode 3: Maximum approximately 30 km/h
- Mode 4: Maximum approximately 60 km/h

### Specifications

| Brand       | Best Motor           |
| ----------- | -------------------- |
| Part Number | G1355700             |
| Power       | 3500 Watt            |
| Voltage     | 32 Volt AC / 48 V DC |
| Current     | 110 Ampere           |
| RPM         | 3000                 |

---

# Speed-sensor

The speed sensor is a quadrature speed sensor. Which uses the Hall-effect to detect six bolts mounted on the rear axle of the kart. The sensor can detect movement at a minimum rate of 3Hz, which equates to approximately 1.5km/h on the kart.

## Interfacing

The Speed Sensor ECU measures the interval between detected bolts, and based on the wheel size converts this data into a speed in hectometers per hour. It then broadcasts this value over the CAN-bus. The CAN-bus is a serial bus which is used to communicate between the ECU and the other components. The ECU is connected to the CAN-bus using a CAN-bus transceiver, and the kart-computer can communicate with the ECU using a CAN-bus interface.

```mermaid
graph TD
NUC{{Intel NUC}}
USBCan[USB CAN-Adapter]

    CanAdapter[CAN-Bus]
    style CanAdapter opacity:0

    MotorECU[Motor ECU]
    MotorController[Motor Controller]
    MotorDevice[Electric Motor]

    SpeedSensorECU[Speed Sensor ECU]
    SpeedSensor[Hall-effect Sensor]

    CanAdapter === MotorECU
    CanAdapter === SpeedSensorECU
    USBCan === CanAdapter

    subgraph Kart brain
        NUC -.- USBCan
    end

    subgraph Motor
        MotorECU -.- MotorController
        MotorController -.- MotorDevice
        SpeedSensorECU -.- SpeedSensor
    end

```

> A solid line depicts the CAN-bus where a dotted line depicts other connections and protocols.

### CAN Message

The [CAN-message](https://en.wikipedia.org/wiki/CAN_bus#Base_frame_format) used to broadcast the current speed is structured as follows:
| **Packet-part:** | ID | DLC | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 | Byte 8 |
| ---------------: | ---------: | ---------------: | :--------------: | :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| **Description:** | Identifier | Data length code | Speed in HM/h | Speed in HM/h | - | | | | | |
| **Type:** | | | byte (1) | byte (2) | | | | | | |
| **Value(s):** | `0x440` | `8` | `0x00` to `0xFF` | `0x00` to `0xFF`- | - | | | | | |
| **Example:** | `0x440` | `0x8` | `0x01` | `0x4A` | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` |

The compound value of bytes 1 and 2 represents the current speed in hectometers per hour.

## Properties

### Specifications

| Brand     | Honeywell        |
| --------- | ---------------- |
| Model     | SNG-QPCA-001     |
| Input     | 4.5 - 26 Volt DC |
| Frequency | 3 Hz - 20 kHz    |

---

# Steer

The steering servo is a servo motor which is connected to the steering wheel. It is an extremely powerful and precise servo motor, which can be controlled to turn the steering wheel to any angle between its minimum and maximum angle. The construction consists of a servo motor and a servo controller.

The steering servo is accompanied by a servo "Leadshine" controller, which in turn is connected to the ECU.

Furthermore, the steering shaft is connected to a steering sensor, which is connected to the CAN-bus. The steering sensor (with integrated ECU) measures the angle of the steering wheel.

```mermaid
graph TD
NUC{{Intel NUC}}
USBCan[USB CAN-Adapter]

    CanAdapter[CAN-Bus]
    style CanAdapter opacity:0

    SteerECU[Steering ECU]
    SteerController[Servo Motor Driver]
    SteerDevice[Servomotor]

    SteerSensorECU[Steering Sensor ECU]

    CanAdapter === SteerECU
    CanAdapter === SteerSensorECU
    USBCan === CanAdapter

    subgraph Kart brain
        NUC -.- USBCan
    end

    subgraph Steering
        SteerECU -.- SteerController
        SteerController -.- SteerDevice
        SteerSensorECU
    end

```

> A solid line depicts the CAN-bus where a dotted line depicts other connections and protocols.

## Interfacing

### Control

The [CAN-messages](https://en.wikipedia.org/wiki/CAN_bus#Base_frame_format) used to control the steering output are structured as follows:

#### Steer to desired angle

| **Packet-part:** |         ID |              DLC |        Byte 1         |        Byte 2         |        Byte 3         |        Byte 4         |
| ---------------: | ---------: | ---------------: | :-------------------: | :-------------------: | :-------------------: | :-------------------: |
| **Description:** | Identifier | Data length code |    Steering angle     |    Steering angle     |    Steering angle     |    Steering angle     |
|        **Type:** |            |                  | 32-bit float (byte 4) | 32-bit float (byte 3) | 32-bit float (byte 2) | 32-bit float (byte 1) |
|    **Value(s):** |    `0x220` |                4 |     `0` to `255`      |     `0` to `255`      |     `0` to `255`      |     `0` to `255`      |
|     **Example:** |    `0x220` |            `0x4` |        `0xAE`         |        `0x64`         |        `0xD7`         |        `0x3E`         |

The little-endian 4-byte float should be a value between `-1.25f` and `1.25f` indicating how to steer (`-1.25f` = maximally steer left, `1.25f` = maximally steer right). The maximum steering value was originally set to 1.0f, this was increased to reduce the turning radius to 5.75 meters without affecting legacy code and recordings.
**⚠ Note: The steering angle in this message should be little-endian.** For example: the float `0.5` would be stored as `[0x00, 0x00, 0x00, 0x3f]`. 1.0 Would be `[0x00, 0x00, 0x80, 0x3f]`. _A useful tool to visualize this can be found [here](https://www.h-schmidt.net/FloatConverter/IEEE754.html)._

#### Steer to desired angle with given speed

| **Packet-part:** |         ID |              DLC |        Byte 1         |        Byte 2         |        Byte 3         |        Byte 4         |        Byte 5        |        Byte 6        |        Byte 7        |        Byte 8        |
| ---------------: | ---------: | ---------------: | :-------------------: | :-------------------: | :-------------------: | :-------------------: | :------------------: | :------------------: | :------------------: | :------------------: |
| **Description:** | Identifier | Data length code |    Steering angle     |    Steering angle     |    Steering angle     |    Steering angle     |        Speed         |        Speed         |        Speed         |        Speed         |
|        **Type:** |            |                  | 32-bit float (byte 4) | 32-bit float (byte 3) | 32-bit float (byte 2) | 32-bit float (byte 1) | 32-bit uint (byte 1) | 32-bit uint (byte 2) | 32-bit uint (byte 3) | 32-bit uint (byte 4) |
|    **Value(s):** |    `0x220` |                8 |     `0` to `255`      |     `0` to `255`      |     `0` to `255`      |     `0` to `255`      |     `0` to `255`     |     `0` to `255`     |     `0` to `255`     |     `0` to `255`     |
|     **Example:** |    `0x220` |            `0x8` |        `0xAE`         |        `0x64`         |        `0xD7`         |        `0x3E`         |        `0x00`        |        `0x00`        |        `0x00`        |        `0x00`        |

The little-endian 4-byte float should be a value between `-1.25f` and `1.25f` indicating how to steer (`-1.25f` = maximally steer left, `1.25f` = maximally steer right). The maximum steering value was originally set to 1.0f, this was increased to reduce the turning radius to 5.75 meters without affecting legacy code and recordings.
**⚠ Note: The steering angle in this message should be little-endian.** For example: the float `0.5` would be stored as `[0x00, 0x00, 0x00, 0x3f]`. 1.0 Would be `[0x00, 0x00, 0x80, 0x3f]`. _A useful tool to visualize this can be found [here](https://www.h-schmidt.net/FloatConverter/IEEE754.html)._

The big-endian 4-byte unsigned integer indicates the steering speed (in steps per second, `1388.9` steps should be approximateley equal to one degree of rotation) and is optional. When 0 is passed, the default speed (`50,000`) will be used.
**⚠ Note: The steering speed in this message should be big-endian.** For example: the integer 295 would be stored as `[0x00, 0x00, 0x01, 0x27]`.

### Feedback

The [CAN-messages](https://en.wikipedia.org/wiki/CAN_bus#Base_frame_format) used to get feedback and get output from the steering sensor are structured as follows:

#### Steering sensor

| **Packet-part:** |         ID |              DLC |        Byte 1         |        Byte 2         | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 | Byte 8 |
| ---------------: | ---------: | ---------------: | :-------------------: | :-------------------: | :----: | :----: | :----: | :----: | :----: | :----: |
| **Description:** | Identifier | Data length code |    Steering angle     |    Steering angle     |   -    |        |        |        |        |        |
|        **Type:** |            |                  | 16-bit short (byte 1) | 16-bit short (byte 2) |   -    |        |        |        |        |        |
|    **Value(s):** |    `0x1E5` |                8 |     `0` to `255`      |     `0` to `255`      |   -    |        |        |        |        |        |
|     **Example:** |    `0x1E5` |            `0x8` |        `0xFF`         |        `0xFC`         | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` |

The steer angle sensed by the steering sensor is a big-endian two byte signed short. For example, `[0xFF, 0xFC]` equals a value of `-4`.

#### Steering ECU

| **Packet-part:** |         ID |              DLC |          Byte 1           |          Byte 2           |        Byte 3         |        Byte 4         |                  Byte 5                   |            Byte 6             | Byte 7 | Byte 8 |
| ---------------: | ---------: | ---------------: | :-----------------------: | :-----------------------: | :-------------------: | :-------------------: | :---------------------------------------: | :---------------------------: | :----: | :----: |
| **Description:** | Identifier | Data length code | Last known steering angle | Last known steering angle | Target steering angle | Target steering angle |                 Direction                 |             Error             |   -    |        |
|        **Type:** |            |                  |    16-bit short (MSB)     |    16-bit short (LSB)     |  16-bit short (MSB)   |  16-bit short (LSB)   |                   bool                    |             bool              |   -    |        |
|    **Value(s):** |    `0x720` |                8 |       `0` to `255`        |       `0` to `255`        |     `0` to `255`      |     `0` to `255`      | `0` (clockwise)<br>`1` (counterclockwise) | `0` (no error)<br>`1` (error) |   -    |        |
|     **Example:** |    `0x720` |            `0x8` |          `0x03`           |          `0x69`           |        `0x90`         |        `0x44`         |                  `0x01`                   |            `0x00`             | `0x00` | `0x00` |

The last known steering angle and the target steering angle are most-significant-bit ordered shorts (`int16_t`).
The direction is a boolean (`0` = clockwise, `1` = counterclockwise).

The error boolean indicates that the ECU has entered the failsafe state. This can be due to two things:

1. The ECU hasn't received any CAN-messages from the steering sensor for at least `0.2` seconds.
2. The steering angle is outside of the acceptable range (`-800` to `800`).

## Properties

### Pictures

| Servo Motor Controller/Driver                                                                                                   | Servo Motor                                                                                                                     | Steering Sensor                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| ![Steering Servo](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Steering-Servo-3.jpg) | ![Steering Servo](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Steering-Servo-4.jpg) | ![Steering Sensor](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Steering-Sensor.jpg) |

### Specifications

#### Servo Controller

| Brand           | Leadshine       |
| --------------- | --------------- |
| Model           | ELD5-400 V2.0   |
| Input (power)   | 24 - 70 Volt DC |
| Input (control) | 12 - 24 Volt DC |
| Rated Power     | 400 Watt        |
| Rated Current   | 10 Ampere       |
| Max. Current    | 30 Ampere       |

#### Servo Motor

| Brand         | Leadshine        |
| ------------- | ---------------- |
| Model         | ACM604V48-T-2500 |
| Serial Number | 42E2500006       |
| Rated Power   | 400 Watt         |
| Rated Torque  | 1.27 Nm          |
| Rated Speed   | 3000 RPM         |
| Rated Current | 10.25 Ampere     |
| Max. Current  | 31.80 Ampere     |
| Rated Voltage | 48 Volt          |

_Fun fact: The steering servo is so powerful that it can easily bend and break the rigid steel frame of the kart and bones of people playing unsafe with the kart._

### Technical Details

Below is a schematic overview of the steering servo and various detailed specifications. _This page is also available in 📃 [pdf format](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.documents/ACM604V48-T-2500.pdf)._

![Documentation](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.documents/ACM604V48-T-2500.png)

- **The specifications of the ELD5-400 V2.0 servo controller are available in 📃 [ELD5-400-Specifications.pdf](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.documents/ELD5-400-Specifications.pdf).**

- **A detailed user manual for the ELD5 driver and motor combination is available in 📃 [ELD5-User-Manual.pdf](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.documents/ELD5-User-Manual.pdf).**

---

# Emergency Stop

For every kart, there is an emergency stop button pair. These devices allow the kart to be shut down remotely, should that be necessary. This is especially useful when the kart is not responding to control anymore or is about to collide with an obstacle.

**⚠ Note: When the kart is driving autonomously, a dedicated watcher should be present and looking at the kart, to be able to shut it down in case of an emergency.**

**⚠ Note: When someone is sitting on the kart, this person should have the stop button mounted in a reachable position at all times.**

## Design

The emergency button pair consists of two devices, a transmitter and a receiver. They are practically identical, but the transmitter has a big stop button and the receiver has an auxiliary connector to interface with the kart.

## Operation

When both devices are turned on, the transmitter will send a signals to the receiver multiple times a second, which includes the state of the button. (pressed or not pressed) When the button is pressed, the receiver will know this and it will open a switch that shorts the auxiliary wires. This will cause the kart to shut down.

Should the receiver not receive any signals from the transmitter for more than the timeout period of 1 second, it will also shut down the kart. This is to prevent the kart from running indefinitely when the transmitter is not working properly, when it is out of range or when its battery is dead.

## Emergency braking

The braking system on the kart is powered separately from the powerline that is shut down when the stop button is pressed. The braking system will detect when the stop button was pressed and automatically fully engage the brakes.

## Usage

Simply turn a paired transmitter and receiver on start their operation, lighting up blue. They will automatically try to connect with eachother. Once connected, the LEDs will turn green (if the button isn't pressed) or red (if the button was already pressed). You can rotate the stop-button to un-press it.

When the the devices experience dropped connections, they may blink or stay orange.

### LED Light overview

| LED Light Color | Kart status       | Description                                                    |
| --------------- | ----------------- | -------------------------------------------------------------- |
| 🟦 Blue         | ⛔ Disabled       | No connection made yet, looking for paired device...           |
| 🟩 Green        | ✅ Enabled        | Connected, button not pressed.                                 |
| 🟥 Red          | ⛔ Disabled       | Connected, button pressed.                                     |
| 🟧 Orange       | ❔ Time-dependent | No connection, the kart will disable after the timeout period. |

### Configuration DIP Switches

The inside of the transmitter and receiver are equipped with DIP switches. These switches can be used to configure the devices.

Using the DIP-switches, both the wireless channel (frequency) and ID can be configured. This allows multiple pairs of emergency stop buttons to be used in the same area without interference.

A transmitter and receiver can be paired by setting the same channel and ID on both devices. No more than one transmitter and one receiver should be paired to the same channel and ID.

#### Possible configurations

The 4 DIP-switches allow for a maximum of 16 different configurations. The first 2 switches are used to configure the channel, the last 2 switches are used to configure the ID.

| 1   | 2   | 3   | 4   | nRF Channel | ID  |
| --- | --- | --- | --- | ----------- | --- |
| 0   | 0   | 0   | 0   | 0           | 0   |
| 0   | 0   | 0   | 1   | 0           | 1   |
| 0   | 0   | 1   | 0   | 0           | 2   |
| 0   | 0   | 1   | 1   | 0           | 3   |
| 0   | 1   | 0   | 0   | 32          | 0   |
| 0   | 1   | 0   | 1   | 32          | 1   |
| 0   | 1   | 1   | 0   | 32          | 2   |
| 0   | 1   | 1   | 1   | 32          | 3   |
| 1   | 0   | 0   | 0   | 64          | 0   |
| 1   | 0   | 0   | 1   | 64          | 1   |
| 1   | 0   | 1   | 0   | 64          | 2   |
| 1   | 0   | 1   | 1   | 64          | 3   |
| 1   | 1   | 0   | 0   | 96          | 0   |
| 1   | 1   | 0   | 1   | 96          | 1   |
| 1   | 1   | 1   | 0   | 96          | 2   |
| 1   | 1   | 1   | 1   | 96          | 3   |

# Properties

## Pictures

| Emergency Stop Button                                                                                               |
| ------------------------------------------------------------------------------------------------------------------- |
| ![Buttons](https://raw.githubusercontent.com/wiki/SelfDrivingChallenge/ClosedCategory/Kart/.images/Stop-Button.jpg) |

## Camera specifications

| Device              | Emergency Stop Button               |
| ------------------- | ----------------------------------- |
| Wireless operation  | nRF24L01+                           |
| Processor           | Arduino Nano ATMEGA328P             |
| Frequency band      | 2.4Ghz                              |
| Channel options     | 4                                   |
| ID options          | 4                                   |
| Range               | 100+ meters in plain sight          |
| Battery             | 1x 18650 3.7v 3200 mAh Lithium cell |
| Charging connection | USB-C                               |
| Charging time       | 2 hours                             |
| Operating time      | 8+ hours                            |
