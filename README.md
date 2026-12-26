# Puck Display Setup

For the round **ESP32-2424S012** screen. You also need Home Assistant on the same network.

## Program the screens

### Setup

Install ESPHome on a computer to program the devices:

1. Follow the [ESPHome installation guide](https://esphome.io/install/).
2. When you install and run it, read the prompts and select the ones to install the **Device Builder**.

It should open a webpage at `localhost:6052` where you can manage your ESPHome devices.

### Programming

1. In Device Builder, create a new device called `puck-display` and select **ESP32-2424S012 Round CYD 1.28"** as the device type. Enter your Wi-Fi name and password if asked.

   > **Note:** The screens only use 2.4 GHz Wi-Fi.

2. Open the editor (the text editor is on the right). Replace everything in it with the contents of the yaml file here:

   <https://github.com/joncantdocker/Home-Assistant-Screen/blob/main/esphome/puck-firmware.yaml>

<img width="2152" height="1157" alt="Screenshot 2026-12-26 164344" src="https://github.com/user-attachments/assets/729d0744-044f-44a6-9c52-a9d21247e5e2" />

3. Navigate to line 23 and click on `key:`.

<img width="1640" height="387" alt="Screenshot 2026-12-26 1644152" src="https://github.com/user-attachments/assets/8b3052ce-4fd2-4894-8d57-aaabcd770436" />

4. Click **Generate new key** and copy the key down. You will need it later.
5. Plug an ESP32 into the computer with a USB data cable, click **Install** in ESPHome and choose the USB port for the ESP32.
6. Make a note of the IP address. You can get it from the device logs after installing in step 6 or from the main page. You will need it later.

<img width="998" height="280" alt="Screenshot 2026-12-26 1717002" src="https://github.com/user-attachments/assets/224458a1-1cc2-419c-8312-84d0420183be" />
<img width="1766" height="771" alt="Screenshot 2026-12-26 1659292" src="https://github.com/user-attachments/assets/e032cab7-f324-4cde-9143-488e3a36e3f3" />

7. Repeat steps 1–6 for each screen. You can use the same device in ESPHome, but you will need to use a different key.

> **Important:** If you lose the keys you will need to reprogram the screens, so make sure to write them down.

| Device name | Key            | IP             |
| ----------- | -------------- | -------------- |
| Shed-1      | `abcd…..1234=` | `192.168.0.10` |
| …           | …              | …              |

## Add the screens to Home Assistant

1. Go to **Settings > Devices & services**. Select **ESPHome** and click the plus. Enter the host IP and key that you saved earlier when asked.
2. Go to **Settings > Automations & scenes > Blueprints** and press **Import Blueprint**. Use this URL, which is my config code:

   <https://github.com/joncantdocker/Home-Assistant-Screen/blob/main/homeassistant/puck_display.yaml>

3. Click the three dots and click **Create Automation**.

<img width="998" height="280" alt="Screenshot 2026-12-26 1717002" src="https://github.com/user-attachments/assets/12939893-a5e8-423e-8e13-842418f9cf4b" />

5. Fill in the automation:
   - **Screen status sensor:** which screen to display on.
   - **Pages:** which data to show on the screen.

<img width="975" height="638" alt="Screenshot 2026-12-26 171753" src="https://github.com/user-attachments/assets/c86e0b61-19a0-4e55-ae4d-86b324c93da8" />

5. Repeat steps 3–4 for each screen.

Swipe left and right on a screen to switch between data.

