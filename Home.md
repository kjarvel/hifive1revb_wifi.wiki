# Welcome to the hifive1revb_wifi wiki!

## WiFi Transparent Transmission example

Start TCP server in Linux terminal:
```
nc -l 50904
```

From [ESP32 AT Instruction Set and Examples](https://www.espressif.com/sites/default/files/documentation/esp32_at_instruction_set_and_examples_en.pdf), chapter 9.3. Transparent Transmission

```
ATE0                   // Echo off
AT+CWMODE=1            // Wi-Fi station mode
AT+CWJAP="ssid","pwd"  // Connects to an AP
AT+CIFSR               // Gets the Local IP Address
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
