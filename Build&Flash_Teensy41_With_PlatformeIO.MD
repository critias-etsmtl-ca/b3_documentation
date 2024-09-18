# Project Migration: Arduino IDE to PlatformIO

This documentation provides a step-by-step guide to transferring an Arduino project, along with its libraries and configurations, from the Arduino IDE to PlatformIO. PlatformIO offers a more flexible and efficient environment for managing and navigating between files and functions. In this example, we will be migrating the **B3_Teensy** project.

## How to Migrate an Arduino Project to PlatformIO

### Step 1: Create a PlatformIO Project for Your Board

1. Install the **PlatformIO** extension in your preferred IDE (such as VS Code).
2. Open PlatformIO and click on **New Project**.
3. Enter a name for your project.
4. Select **Teensy 4.1** as your board.
5. Choose the **Arduino** framework.
6. Click **Finish**.

> **Note**: The project will typically be created in the default location: `Documents\PlatformIO\Projects`.

### Step 2: Import Your Project Files

1. Navigate to the `src` folder in your newly created PlatformIO project.
2. Delete any existing files (usually just the default `main.cpp`).
3. Copy and paste all your project files (.h, .cpp) from your Arduino project into the `src` folder.

> **Optional**: For better file organization, you can:
- Put your main.cpp and any other (`.cpp`) file in  `src` 
- Put (`.h`) files at (`Include`) folder.
- If you have developed functions in specific files that could serve as libraries, you can move those files to the `lib` folder in your PlatformIO project.

### Step 3: Handle Specific Hardware or Driver Configurations

If your project includes hardware-specific configurations or custom drivers, you can access the corresponding files through PlatformIO:

1. Navigate to `\.platformio\packages\framework-arduinoteensy\cores` from your user folder in Windows.
2. This directory contains all the core files and configurations related to the Teensy board.

> **Tip**: If you're having trouble locating specific hardware files, use PlatformIO's built-in navigation:
- For example, if you need to find the implementation of `Serial.println()`, type `Serial.println()` in your code, then **Ctrl + Right-Click** on "Serial". PlatformIO will open the corresponding file, allowing you to trace the path to other hardware files you may need to configure.

By following these steps, you can easily migrate and manage your Arduino project within PlatformIO, enjoying more advanced features and file management capabilities.