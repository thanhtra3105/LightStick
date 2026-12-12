# LightStick -- Smart Interactive IoT Light

```
## 1. Project Overview

**LightStick** is a smart lighting project built around the ESP32-C3
platform, combining Embedded Systems, the Internet of Things (IoT), and
mobile application development.

The project aims to create a connected lighting device that supports
remote control, customizable operation, and future interaction between
multiple LightStick devices.

The system consists of three main components:

-   **Hardware:** Electronic circuit design, LED lighting, sensors, and
    the device enclosure.
-   **Firmware:** Embedded software running on the ESP32-C3 to manage
    hardware, connectivity, and device functions.
-   **Mobile Application:** An Android application for controlling,
    configuring, and managing LightStick devices.

## 2. System Architecture

``` text
                  LIGHTSTICK SYSTEM
                         |
          +--------------+--------------+
          |              |              |
       Hardware       Firmware      Mobile App
          |              |              |
       ESP32-C3       ESP-IDF       Android
          |              |              |
          +--------------+--------------+
                         |
                   Wi-Fi Network
                         |
                  ESP RainMaker
                         |
                  Cloud Services
```

### Main Components

  -----------------------------------------------------------------------
  Component               Platform / Technology   Purpose
  ----------------------- ----------------------- -----------------------
  Hardware                ESP32-C3 and peripheral Controls lighting and
                          circuits                collects sensor signals

  Firmware                ESP-IDF                 Handles device logic
                                                  and hardware management

  IoT Platform            ESP RainMaker           Enables cloud-based
                                                  device management and
                                                  control

  Mobile App              Android                 Provides the user
                                                  interface for device
                                                  control and management

  OTA                     ESP RainMaker / ESP-IDF Supports remote
                                                  firmware updates

  Monitoring              ESP Insights            Supports device
                                                  monitoring and
                                                  diagnostics
  -----------------------------------------------------------------------

## 3. Repository Structure

The repository uses separate branches to keep firmware and Android
application development independent.

### 3.1. `main` Branch -- Firmware

The `main` branch contains the firmware source code for the ESP32-C3.

``` text
LightStick/
│
├── .vscode/
│   └── Configuration files
│
├── components/
│   └── app_wifi/
│       └── Wi-Fi application component
│
├── main/
│   └── Main firmware source code
│
├── managed_components/
│   └── ESP-IDF managed dependencies
│
├── CMakeLists.txt
├── dependencies.lock
├── partitions.csv
├── sdkconfig
├── sdkconfig.defaults
└── README.md
```

**Directory and file descriptions:**

  -----------------------------------------------------------------------
  Directory / File                    Description
  ----------------------------------- -----------------------------------
  `main/`                             Contains the main firmware source
                                      code and application logic.

  `components/`                       Contains project-specific
                                      components.

  `components/app_wifi/`              Handles Wi-Fi-related
                                      functionality.

  `managed_components/`               Contains dependencies managed by
                                      ESP-IDF Component Manager.

  `.vscode/`                          Contains Visual Studio Code
                                      development environment settings.

  `CMakeLists.txt`                    Defines the ESP-IDF build
                                      configuration.

  `dependencies.lock`                 Records the resolved component
                                      dependency versions.

  `partitions.csv`                    Defines the ESP32-C3 flash
                                      partition layout.

  `sdkconfig`                         Stores the current ESP-IDF project
                                      configuration.

  `sdkconfig.defaults`                Provides default ESP-IDF
                                      configuration values.
  -----------------------------------------------------------------------

### 3.2. `app_android` Branch -- Mobile Application

The `app_android` branch contains the Android application source code
and is maintained independently from the firmware.

The application is intended to provide:

-   LightStick device management and connection.
-   Device control through ESP RainMaker.
-   Customization of lighting and device settings.
-   Device status display.
-   OTA firmware update support.
-   ESP Insights monitoring integration.

**Note:** The `main` and `app_android` branches are maintained
independently. They do not share commit history and are not intended to
contain each other's source code.

## 4. LightStick Features

### 4.1. Firmware Features

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  Smart Lighting Control              Controls the LED lighting system.

  Wi-Fi Connectivity                  Connects the device to a Wi-Fi
                                      network.

  ESP RainMaker Integration           Integrates with the IoT platform
                                      for cloud-based device management
                                      and control.

  OTA Firmware Update                 Enables firmware updates without
                                      requiring a direct USB connection
                                      to a computer.

  ESP Insights                        Collects device diagnostics, logs,
                                      and operational data for monitoring
                                      and troubleshooting.

  Microphone Input                    Captures audio signals for
                                      sound-responsive and interactive
                                      features.
  -----------------------------------------------------------------------

### 4.2. Android Application Features

-   Connects to and manages LightStick devices.
-   Controls devices through ESP RainMaker.
-   Customizes lighting settings and operating modes.
-   Displays device status.
-   Supports OTA firmware updates.
-   Integrates ESP Insights for device monitoring.

### 4.3. Planned Features

The following features are planned for future development:

-   **Device-to-Device Interaction:** Enables interaction between two or
    more LightStick devices.
-   **Proximity Detection:** Detects nearby LightStick devices using
    wireless signal strength.
-   **Smart Interaction:** Creates lighting effects based on sensor
    input and environmental conditions.
-   **Advanced Customization:** Expands personalization options for
    lighting effects and operating modes.

*Feature availability will be updated as implementation and integration
progress.*

## 5. Technologies

  Technology      Purpose
  --------------- ----------------------------------------------
  ESP32-C3        Main microcontroller
  ESP-IDF         Embedded development framework
  C / C++         Firmware programming languages
  FreeRTOS        Real-time task and resource management
  ESP RainMaker   IoT device management platform
  MQTT            Messaging protocol used in IoT communication
  HTTPS           Secure communication and update support
  ESP Insights    Firmware monitoring and diagnostics
  Android         Mobile application platform
  Java / XML      Android application development

## 6. Firmware Setup and Build Instructions

### 6.1. Prerequisites

-   ESP-IDF development framework.
-   Visual Studio Code with the ESP-IDF extension, or ESP-IDF Command
    Prompt.
-   Python and the tools installed with ESP-IDF.
-   ESP32-C3 development board.
-   USB cable that supports data transfer.

### 6.2. Clone the Repository

``` bash
git clone https://github.com/thanhtra3105/LightStick.git
cd LightStick
```

### 6.3. Switch to the Firmware Branch

``` bash
git switch main
```

### 6.4. Set the Target Chip

``` bash
idf.py set-target esp32c3
```

### 6.5. Build the Firmware

``` bash
idf.py build
```

### 6.6. Flash the Firmware

``` bash
idf.py -p PORT flash
```

Replace `PORT` with the serial port assigned to the ESP32-C3 (for
example, `COM5` on Windows).

### 6.7. Open the Serial Monitor

``` bash
idf.py -p PORT monitor
```

## 7. Git Branch Management

The repository uses separate branches to manage each part of the system.

  Branch          Contents              Development Area
  --------------- --------------------- ------------------------
  `main`          ESP32-C3 firmware     Embedded Systems / IoT
  `app_android`   Android application   Mobile Development

### Development Workflow

**Firmware Development**

``` bash
git switch main
git pull origin main
```

After making changes:

``` bash
git add .
git commit -m "Update firmware"
git push origin main
```

**Android Application Development**

``` bash
git switch app_android
git pull origin app_android
```

After making changes:

``` bash
git add .
git commit -m "Update Android application"
git push origin app_android
```

**Branching Guidelines:**

-   Do not merge `main` into `app_android`, or vice versa.
-   Keep Android application source code out of the firmware branch.
-   Keep firmware source code out of the Android application branch.
-   Maintain separate commit histories for each branch.

## 8. Development Roadmap

LightStick is planned to evolve through the following stages:

  -----------------------------------------------------------------------
  Phase                               Focus
  ----------------------------------- -----------------------------------
  Phase 1                             Complete the hardware design and
                                      core firmware functionality.

  Phase 2                             Integrate ESP RainMaker and the
                                      Android application.

  Phase 3                             Complete OTA Firmware Update and
                                      ESP Insights integration.

  Phase 4                             Develop interaction features
                                      between multiple LightStick
                                      devices.

  Phase 5                             Improve performance, reliability,
                                      and expand the LightStick
                                      ecosystem.
  -----------------------------------------------------------------------

## 9. Repository

**GitHub:** https://github.com/thanhtra3105/LightStick

-   **Firmware:** `main`
-   **Android Application:** `app_android`

------------------------------------------------------------------------

**LightStick -- Smart, Connected and Interactive Lighting.**
