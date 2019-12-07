## WiFi Transparent Transmission Example

Start a TCP server in Linux terminal:
```
nc -l 50904
```

From [ESP32 AT Instruction Set and Examples](https://www.espressif.com/sites/default/files/documentation/esp32_at_instruction_set_and_examples_en.pdf), chapter 9.3. Transparent Transmission

```
ATE0                   // Echo off
AT+CWMODE=1            // Wi-Fi station mode
AT+CWJAP="ssid","pwd"  // Connects to an AP
AT+CIFSR               // Get the Local IP Address
AT+CIPSTART="TCP","192.168.1.101",50904 // Establish TCP connection
AT+CIPMODE=1           // Transparent transmission mode
AT+CIPSEND             // Start sending data

 Hello from Hifive!
 Transparent Mode!
 +++                   // Ends transparent transmission mode

AT+CIPMODE=0           // Stop transparent transmission mode
AT+CIPCLOSE            // Close TCP connection
AT+CWQAP               // Disconnect from AP
AT+CWMODE=0            // Turn off Wi-Fi
```
![Wifi_transparent_mode](https://user-images.githubusercontent.com/26838069/70353321-6c8e7a00-186d-11ea-8824-ab23bc14f306.png)


## BLE iBeacon Example
From [ESP32 AT Instruction Set and Examples](https://www.espressif.com/sites/default/files/documentation/esp32_at_instruction_set_and_examples_en.pdf), chapter 9.5. BLE AT Examples 

```
AT+BLEINIT=2           // BLE server
AT+BLEADVDATA="0201061aff4c000215fda50693a4e24fb1afcfc6eb0764782527b7f206c5"    //  iBeacon Advertisement Example
AT+BLEADVSTART         // Start advertising
AT+BLEADDR?            // Show BLE address

AT+BLEADVSTOP          // Stop advertising
AT+BLEINIT=0           // BLE off
```

![BLE_scanner](https://user-images.githubusercontent.com/26838069/70354070-060a5b80-186f-11ea-8085-2e2648d83795.png)

## WiFi TCP Server Example
From [ESP32 AT Instruction Set and Examples](https://www.espressif.com/sites/default/files/documentation/esp32_at_instruction_set_and_examples_en.pdf), chapter 9.4. ESP32 as a TCP Server in Multiple Connections 

```
ATE0                   // Echo off
AT+CWMODE=1            // Wi-Fi station mode
AT+CWJAP="ssid","pwd"  // Connects to an AP
AT+CIFSR               // Get the Local IP Address
AT+CIPMUX=1            // Enable multiple connections
AT+CIPSERVER=1,50200   // Start TCP server on port 50200
AT                     // Show received data
```
![WiFi_TCP_server](https://user-images.githubusercontent.com/26838069/70377831-5dfd9c80-1919-11ea-9622-977ee9d8fd24.png)
