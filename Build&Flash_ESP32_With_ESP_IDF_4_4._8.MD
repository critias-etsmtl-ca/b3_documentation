
### LSL for ESP32S3 (Developed September 2024)

**Note**: intil 2024-Sep, The LSL for ESP32S3 does not work with the latest versions of ESP-IDF. It has been tested multiple times without success in establishing a connection. Additionally, when using VS Code, ESP-IDF 4.4.8 witch is working with LSL is not accessible from the menu, so an alternative method is required to use this version.

#### Steps to Install ESP-IDF V4.4.8

1. **Download ESP-IDF V4.4.8**  
   Access the download link: [ESP-IDF V4.4.8](https://dl.espressif.com/dl/esp-idf/).

2. **Install ESP-IDF V4.4.8**  
   - Run the downloaded executable file.
   - Select your preferred language (e.g., English) and press OK.
   - Accept the agreement and continue by clicking "Next" repeatedly (do not change any settings).
   - Click "Install" to proceed with the installation.  
     ESP-IDF V4.4.8 will be installed in the following directory:  
     `C:\Espressif\frameworks\esp-idf-v4.4.8`.

3. **Configure ESP-IDF in VS Code**  
   - Open VS Code.
   - Click on the **ESPRESSIF** icon in the side panel.
   - Select **Configure ESP-IDF extension** and choose the **Express** option.
   - In the **Select ESP-IDF version** step, choose **Find ESP-IDF in your system**.
   - For **Enter ESP-IDF directory (IDF_PATH)**, input the path from the installation process:  
     `C:\Espressif\frameworks\esp-idf-v4.4.8`.
   - Click **Install** to finalize the configuration.

4. **Restart VS Code**  
   After completing the setup, close and reopen VS Code.

#### Flashing the ESP32S3 Board

1. Select **ESP-IDF V4.4.8** from the bottom status bar in VS Code.
2. Select the appropriate board and COM port.
3. Build the project first, and then proceed to flash the ESP32S3 board.
