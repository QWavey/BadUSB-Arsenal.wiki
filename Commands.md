# NOTE:
ALMOST ALL COMMANDS WITH "✅" ARE COMPLETED AND INTEGRATED IN THE SCRIPT. THE REST NOT.



✅ Basic Functions
| Command        | Example               | Description                    |
| -------------- | --------------------- | ------------------------------ |
| `REM`          | `REM Hello World!`    | Comment line                   |
| `DELAY`        | `DELAY 1000`          | Wait in ms                     |
| `DEFAULTDELAY` | `DEFAULTDELAY 200`    | Default delay between commands |
| `STRING`       | `STRING Hello World!` | Types text                     |
| `REPEAT`       | `REPEAT 3`            | Repeats last command           |
| `LOCALE`       | `LOCALE DE`           | Switches keyboard layout       |
| `KEYCODE`      | `KEYCODE 0x02 0x04`   | Sends HID keycodes             |
| `LED`          | `LED 40 20 10`        | Sets RGB color                 |

✅ Modifier & Special Keys
| Command       | Aliases      | Description  |
| ------------- | ------------ | ------------ |
| `CTRL`        | `CONTROL`    | Control key  |
| `SHIFT`       | -            | Shift key    |
| `ALT`         | -            | Alt key      |
| `WINDOWS`     | `GUI`        | Windows key  |
| `ENTER`       | -            | Enter/Return |
| `TAB`         | -            | Tab          |
| `ESC`         | `ESCAPE`     | Escape       |
| `DELETE`      | `DEL`        | Delete       |
| `UP`          | `UPARROW`    | Up arrow     |
| `DOWN`        | `DOWNARROW`  | Down arrow   |
| `LEFT`        | `LEFTARROW`  | Left arrow   |
| `RIGHT`       | `RIGHTARROW` | Right arrow  |
| `CAPSLOCK`    | -            | Caps Lock    |
| `NUMLOCK`     | -            | Num Lock     |
| `PRINTSCREEN` | -            | Print Screen |

✅ Advanced Features
| Feature                   | Command Example                     | Description                |
| ------------------------- | ----------------------------------- | -------------------------- |
| **Conditional Execution** | `IF_PRESENT SSID="MyWiFi"`          | Runs only if SSID found    |
| **Conditional Execution** | `IF_NOTPRESENT SSID="Guest"`        | Runs if SSID not found     |
| **Hold Keys**             | `HOLD SHIFT 10`                     | Hold SHIFT for 10s         |
| **Hold Keys**             | `HOLD_TILL_STRING`                  | Hold until next STRING     |
| **Rowed Payloads**        | `BEGIN_ROWER … END_ROWER`           | Chain .txt     payloads    |
| **Math Ops**              | `VAR1=5` + `VAR2=3` → `VAR1+VAR2=8` | Supports + - × ÷           |
| **Variables**             | `VAR myVar=Hello`                   | Define and reuse variables |
| **Self-Destruct**         | `SELFDESTRUCT password`             | Erases firmware            |


## WiFi Automation

These variables control WiFi behavior based on the presence of a specific SSID.

| Variable | Description |
|----------|-------------|
| `WIFI_OFF_WHEN_WIFI="SSID" IS_ONLINE` | Turn WiFi off when the specified SSID is online. |
| `WIFI_OFF_WHEN_WIFI="SSID" IS_OFFLINE` | Turn WiFi off when the specified SSID is offline. |
| `WIFI_ON_WHEN_WIFI="SSID" IS_ONLINE` | Turn WiFi on when the specified SSID is online. |
| `WIFI_ON_WHEN_WIFI="SSID" IS_OFFLINE` | Turn WiFi on when the specified SSID is offline. |

---

## Bluetooth Automation

These variables control Bluetooth behavior based on the presence of a specific SSID.

| Variable | Description |
|----------|-------------|
| `BLUETOOTH_OFF_WHEN_WIFI="SSID" IS_ONLINE` | Turn Bluetooth off when the specified SSID is online. |
| `BLUETOOTH_OFF_WHEN_WIFI="SSID" IS_OFFLINE` | Turn Bluetooth off when the specified SSID is offline. |
| `BLUETOOTH_ON_WHEN_WIFI="SSID" IS_ONLINE` | Turn Bluetooth on when the specified SSID is online. |
| `BLUETOOTH_ON_WHEN_WIFI="SSID" IS_OFFLINE` | Turn Bluetooth on when the specified SSID is offline. |

---

## Client Connection Triggers

These variables can be used to trigger actions based on client connectivity status for WiFi or Bluetooth.

| Variable | Description |
|----------|-------------|
| `IF_CLIENT_CONNECTED_BLUETOOTH` | Trigger action when a client connects via Bluetooth. |
| `IF_CLIENT_CONNECTED_WIFI` | Trigger action when a client connects via WiFi. |
| `IF_CLIENT_DISCONNECTED_WIFI` | Trigger action when a client disconnects from WiFi. |
| `IF_CLIENT_DISCONNECTED_BLUETOOTH` | Trigger action when a client disconnects from Bluetooth. |
| `IF_CLIENT_CONNECTED` | Trigger action when a client connects (generic). |
| `IF_CLIENT_DISCONNECTED` | Trigger action when a client disconnects (generic). |
| `IF_CLIENT_CONNECTED_DISCONNECTED` | Trigger action on any connection/disconnection event. |
| `IF_CLIENT_CONNECTED_DISCONNECTED_BLUETOOTH` | Trigger action on Bluetooth connection/disconnection. |
| `IF_CLIENT_CONNECTED_DISCONNECTED_WIFI` | Trigger action on WiFi connection/disconnection. |

---
# OS_DETECTION
| Step | Command / Code | Description / Output |
|------|----------------|----------------------|
| 1 | `VAR DETECT_OS = cmd /c reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion" /v ProductName \| find "ProductName" \| clip` | Detects the Windows Product Name and copies it to the Clipboard. |
| 2 | `STRING DETECT_OS` | Prints the copied OS information. |
| 3 | `IF_DETECT_OS_INCLUDES = "Windows"` → `STRING This is a Windows device` | Detects and prints if it’s a Windows system. |
| 4 | `IF_DETECT_OS_INCLUDES = "Linux"` → `STRING This is a Linux device` | Detects and prints if it’s a Linux system. |
| **Example Output** | `ProductName    REG_SZ    Windows 10 Home` | — |



---

# Automation, Time, Events, and Network
| Command                 | Example                                                                                                                                      | Description / Notes                                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **GET_TIME**            | `GET_TIME de`                                                                                                                                | Retrieves current time from an NTP/time server for the specified region (e.g., "de" for Germany). Supports 24-hour format. |
| **RUN_AT_TIME**         | `RUN_AT_TIME = 1PM, de` <br> `RUN_AT_TIME = 1PM 10, de` <br> `RUN_AT_TIME = 20:00`                                                           | Schedules execution of commands at a specific time. Accepts regional time zones.                                           |
| **VAR Time = GET_TIME** | `VAR Time = GET_TIME de` <br> `STRING Time`                                                                                                  | Stores current time in a variable for later use.                                                                           |
| **GET_DAY**             | `GET_DAY de`                                                                                                                                 | Retrieves the current day of the week for the specified region.                                                            |
| **RUN_AT_DAY**          | `RUN_AT_DAY = monday` <br> `RUN_AT_TIME = 13:30, de`                                                                                         | Executes commands on a specific day and optionally at a specific time.                                                     |
| **RUN_WHEN_WIFI**       | `RUN_WHEN_WIFI = "SSID" IS_ONLINE` <br> `STRING RUN_WHEN_WIFI is Online!` <br> `RUN_WHEN_WIFI = "SSID" IS_OFFLINE`                           | Triggers commands when a specific WiFi network is online or offline.                                                       |
| **WAIT_FOR_EVENT**      | `WAIT_FOR_EVENT = USB_CONNECTED` <br> `STRING USB is connected!` <br> `WAIT_FOR_EVENT = USB_DISCONNECTED` <br> `STRING USB is disconnected!` | Pauses execution until a specific system event occurs (USB connection/disconnection).                                      |
| **HTTP_REQUEST**        | `HTTP_REQUEST = "http://example.com/api"`                                                                                                    | Sends an HTTP GET request to the specified URL. **Requires WiFi connection.**                                              |
| **HTTPS_REQUEST**       | `HTTPS_REQUEST = "https://example.com/api"`                                                                                                  | Sends an HTTPS GET request to the specified URL. **Requires WiFi connection.**                                             |

---
# Specific Commands
| Command           | Example                                                           | Description                                                       |
| ----------------- | ----------------------------------------------------------------- | --------------------------------------------------------------|
| **SHUTDOWN**      | `SHUTDOWN 1000`                                                   | Shuts down the device in 1 second.                              |
| **REBOOT**        | `REBOOT NOW / REBOOT 1000`                                        | Reboots the device immediately / in 1 second.                                   |
| **PING**          | `PING 8.8.8.8`                                                    | Pings a host to check connectivity. **Requires WiFi connection.** |
| **DOWNLOAD_FILE** | `DOWNLOAD_FILE https://example.com/file.txt`                      | Downloads a file from the internet. **Requires WiFi connection.** |
| **UPLOAD_FILE**   | `UPLOAD_FILE FILE_DIR_ON_SD DIRECT_UPLOAD_FIELD_URL_TO_UPLOAD_TO` | Uploads a file to a server. **Requires WiFi connection.**     |



IDEA: BLUETOOTH DEVICE DETECTION (DETECT WHEN AN BLEUTOOTH DEVICE IS ONLINE)
