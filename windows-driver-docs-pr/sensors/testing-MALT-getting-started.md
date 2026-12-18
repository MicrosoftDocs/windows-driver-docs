---
title: Getting Started With MALT
description: How to upload firmware to the MALT and how to calibrate it using SensorExplorer.
ms.date: 01/11/2024
ms.topic: get-started
ai-usage: ai-assisted
---

# Getting started with MALT

This topic defines how to upload firmware to the MALT as well as how to calibrate the sensors using SensorExplorer. We recommended that the PC controlling the microcontroller is also the system or device under test (SUT/DUT).

## Orienting the MALT

| Front of the MALT (AMBIENT FACING) | Back of the MALT (SCREEN FACING) |
|----|----|
| :::image type="content" source="images/MALTFront.jpg" alt-text="Photo of the MALT sensor board front, which contains the ambient-facing color and light sensors."::: | :::image type="content" source="images/MALTBack.jpg" alt-text="Photo of the MALT sensor board back, which contains the screen-facing color and light sensors."::: |

## Setting up the hardware

:::image type="complex" source="images/MALTSetup.png" alt-text="Photo of the MALT hardware setup and cable connections among the Arduino Mega, controller board, and sensor board.":::
The Arduino Mega is on the left. A rainbow ribbon cable connects its back pins to the MALT controller board on the right. A USB cable connects to the Arduino at the far left. Ethernet cables connect to the right sides of the controller board and sensor board. Red arrows label the Arduino, controller board, and sensor board.
:::image-end:::

1. Connect an **Arduino Mega** to your device using a [USB 2.0 cable Type A/B](https://store-usa.arduino.cc/products/usb-2-0-cable-type-a-b).

1. Connect the MALT Controller Board to the back pins of the Arduino Mega using the rainbow ribbon cable.

1. Connect the MALT Controller Board to the MALT Sensor Board using a CAT5(x) or CAT6(x) cable. (Ex. CAT5, CAT5e, CAT6, etc.)

    > [!NOTE]
    >  The ethernet cable used to connect the MALT Controller Board with the MALT Sensor Board must have all 8 wires and those wires must not cross.

1. Press the reset button on the Arduino Mega.

    :::image type="content" source="images/resetbutton.png" alt-text="Photo of the Arduino Mega with a red arrow pointing to its reset button near the center of the board.":::

## Acquiring the necessary files

1. Create a folder named *MALT* on your computer's C drive. The filepath should be *C:\MALT*. We will place all of the necessary files and cloned repositories here.

1. Clone the [busiotools repository](https://github.com/microsoft/busiotools) to your *MALT* folder. The filepath should be *C:\MALT\busiotools*.

1. Clone the [SerialCommand](https://github.com/kroimon/Arduino-SerialCommand) and [SoftI2CMaster](https://github.com/sastorer/SoftI2CMaster) repositories to your *MALT* folder. The filepaths should be *C:\MALT\Arduino-SerialCommand* and *C:\MALT\SoftI2CMaster* respectively.

## Updating the MALT firmware

The MALT is run by an Arduino which requires firmware to set up and interact with the sensors on the MALT board.

1. Acquire and setup the Arduino command line interface.
    1. Download the latest version of the [arduino-cli](https://arduino.github.io/arduino-cli/latest/installation/#download) and save it to your computer.

    1. Add the arduino-cli to your [PATH variable](/windows-server/administration/windows-commands/path), if you haven't already.

        > [!NOTE]
        > Please ensure you close your command prompt and open a new command prompt after adding arduino-cli to your PATH variable!

    1. Run the following from an elevated command prompt:

        ```console
        arduino-cli config init
        arduino-cli core update-index
        arduino-cli core install arduino:avr
        ```

1. Add necessary libraries from the Arduino library manager by running the following from an elevated command prompt:

    ```console
    arduino-cli lib install MatrixMath
    arduino-cli lib install AsyncDelay
    ```

1. Identify the COM port assigned to the Arduino by running the following from an elevated command prompt:

    ```console
    arduino-cli board list
    ```

1. Upload the firmware to the Arduino by running the following from an elevated command prompt, and replacing the X in COMX to the COM port number identified in the previous step:

    ```console
    arduino-cli compile --fqbn arduino:avr:mega --port COMX --upload --library C:\MALT\Arduino-SerialCommand --library C:\MALT\SoftI2CMaster C:\MALT\busiotools\sensors\tools\MALT\Code\malt
    ```

    A successful compilation ends with program storage and dynamic memory usage information, as this screenshot shows:

    :::image type="complex" source="images/expectedoutput.png" alt-text="Screenshot of Arduino CLI output after the MALT firmware compiles.":::
    Arduino CLI output shows repeated compiler notes from `SoftWire.h` about candidate `requestFrom` functions. The final lines report: `Sketch uses 12768 bytes (5%) of program storage space. Maximum is 253952 bytes.` and `Global variables use 639 bytes (7%) of dynamic memory, leaving 7553 bytes for local variables. Maximum is 8192 bytes.`
    :::image-end:::

## Calibrating the MALT color sensors

The MALT's color sensors don't come factory calibrated for real-world colors. Use this process to calibrate the sensors for accurate readings. **You must calibrate the MALT for both the ambient color sensor and the screen color sensor.** You only need to complete this process once per sensor board. The memory chips on the PCB save the setting. To refresh the setting, press the reset button on the Arduino.

1. Plug the MALT into a USB port on the SUT.

1. Open [SensorExplorer](testing-sensor-explorer.md) and select **3) MALT**. Select the correct Vid/Pid in the **Device Selection** pane and then select **Connect to device**.

    :::image type="content" source="images/connectdevice.png" alt-text="Screenshot of SensorExplorer with MALT selected, an Arduino device highlighted, and the Connect to device button available.":::

1. Select the **Calibration** tab.

    :::image type="content" source="images/calibrationtab.png" alt-text="Screenshot of SensorExplorer with the MALT Home tab selected and the Calibration tab next to it at the top.":::

1. Known color values are the key to any calibration process. These values come from a sensor that is already calibrated and has correct values. Gather these values by using a hand-held externally calibrated device like the i1Display Pro to capture XYZ values and three colored light sources representing red, green, and blue. For example, use the following red, green, and blue color samples to calibrate the hand-held device. Any device with verifiably correct values, such as an existing calibrated PC, can be used to find these numbers. To be most effective, these XYZ values should be around the 0-100 range. Gather these values for a red display, a blue display, and a green display.

    :::image type="content" source="images/red.jpg" alt-text="Illustration of a solid red color block that serves as a calibration display target."::: :::image type="content" source="images/green.jpg" alt-text="Illustration of a solid green color block that serves as a calibration display target."::: :::image type="content" source="images/blue.jpg" alt-text="Illustration of a solid blue color block that serves as a calibration display target.":::

    Put the observed values into the **Known Values** 3x3 matrix using the following pattern:

    ```console
    ┌                                                            ┐
    │Known RED X value | Known BLUE X value | Known GREEN X value│
    │Known RED Y value | Known BLUE Y value | Known GREEN Y value│
    |Known RED Z value | Known BLUE Z value | Known GREEN Z value│
    └                                                            ┘
    ```

    :::image type="content" source="images/KnownValues.png" alt-text="Screenshot of the SensorExplorer Known Values section with an empty three-by-three matrix for values from 0 through 100.":::

1. Raw or uncalibrated values are the values that come out of the currently uncalibrated MALT color sensor before any math or calibration is applied. Gather these values by pointing the MALT at the same display colors you gathered your known values from. This step is important and makes the equation reliable. Decide whether you are calibrating the screen facing sensor or the ambient facing sensor. This decision will determine which UI button to press when collecting the data.

    Point the desired sensor at the following red, green, and blue color samples in order. For each color, select either **Read Screen** or **Read Ambient**, based on the sensor you're calibrating.

    :::image type="content" source="images/red.jpg" alt-text="Illustration of a solid red color block that serves as a calibration display target."::: :::image type="content" source="images/green.jpg" alt-text="Illustration of a solid green color block that serves as a calibration display target."::: :::image type="content" source="images/blue.jpg" alt-text="Illustration of a solid blue color block that serves as a calibration display target.":::

    This step fills the **Raw Uncalibrated Values** 3x3 matrix with nine values, as shown in this screenshot.

    :::image type="complex" source="images/RawValues.png" alt-text="Screenshot of the SensorExplorer Raw Uncalibrated Values matrix and buttons for reading screen or ambient colors.":::
    The matrix contains rows `0.15, 0.39, 1.20`; `0.32, 1.22, 0.32`; and `0.32, 0.53, 0.16`. Each row has buttons to read the corresponding red, green, or blue value from either the screen or ambient sensor.
    :::image-end:::

1. Once you populate the Known Values and Raw Uncalibrated Values matrices, select **Calculate**. The **Calibrated Values** 3x3 matrix then contains nine calculated values, as shown in this screenshot.

    :::image type="complex" source="images/CalibratedValues.png" alt-text="Screenshot of the SensorExplorer Calibrated Values matrix with Calculate, Calibrate Top, and Calibrate Bottom buttons.":::
    The calculated calibration matrix contains rows `4.551, -48.116, 174.876`; `-10.833, 54.819, 16.718`; and `84.274, -4.656, -28.807`. The **Calculate**, **Calibrate Top**, and **Calibrate Bottom** buttons follow the matrix.
    :::image-end:::

    Once these numbers have been generated, select *either* **Calibrate Top** *or* **Calibrate Bottom** as determined by the sensor you are calibrating.

## Testing the MALT calibration

After you calibrate both the screen color sensor and the ambient color sensor, select **Home** in the MALT section.

:::image type="content" source="images/calibrationtab.png" alt-text="Screenshot of SensorExplorer with the MALT Home tab selected and Sensor Data buttons available.":::

On the **Home** tab, any button in the **Sensor Data** section returns non-negative numbers when you select it.

## Troubleshooting

1. When calibrating, your raw values are the same whether you press **Read Screen RED**, **Read Screen GREEN**, or **Read Screen BLUE** (similarly true with **Read Ambient**).

    - Ensure the MALT sensor board is connected via an ethernet cable.

    - Next, check that the cable you're using can support Power Over Ethernet (POE). All CAT5 or better cables support this.

    - Finally, try pressing the reset button on the Arduino Mega if you are sure that your cable suppports POE.

1. When calibrating, your calibration matrix contains "NaN" in one of the squares after pressing the **Calculate** button.

    - Ensure that your raw values are giving different numbers for RED, GREEN, and BLUE.

    - Ensure that you are holding the MALT sensor over red when pressing **RED**, green when pressing **GREEN**, and blue when pressing **BLUE**.

    - If your raw values still don't differ, check the first troubleshooting item.

1. Once calibration is done (i.e. you have selected calibrate top or calibrate bottom) your sensor reads unreasonable values on the home screen.

    - Ensure you actually did select the **Calibrate Top** or **Calibrate Bottom** buttons.

    - If you're sure you calibrated the top and bottom sensors correctly by using these instructions, email <sensortools@microsoft.com>.

If this troubleshooting section doesn't address your issues, please email <sensortools@microsoft.com>.
