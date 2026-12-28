# ESP32-S3 Firmware Projects

Four firmware projects for the ESP32-S3, written in C with ESP-IDF and FreeRTOS. They cover task synchronization, USB mass storage, Wi-Fi networking with an on-chip website, and firmware updates with rollback.

Each project is documented as a PDF slide deck with requirements, key code excerpts, serial logs and test results. The full source code is not in this repository.

| # | Project | Main topics | Report |
|---|---------|-------------|--------|
| 1 | [FreeRTOS task sync and button gestures](#1-freertos-task-sync-and-button-gestures) | Tasks, queues, notifications, semaphores, profiling | [PDF](ESP32-S3_FreeRTOS_Task%20Sync_Multi-Button%20Gestures.pdf) |
| 2 | [USB mass storage device](#2-usb-mass-storage-device) | TinyUSB MSC, SDMMC, FAT | [PDF](ESP32-S3%20as%20a%20USB%20Mass%20storage%20device_TinyUSB_MSC.pdf) |
| 3 | [REST client, REST server and website on a chip](#3-rest-client-rest-server-and-website-on-a-chip) | Wi-Fi AP+STA, NAT, HTTP, WebSocket, LittleFS, NVS | [PDF](ESP32-S3%20as%20REST%20API%20Client%20and%20Web%20Server.pdf) |
| 4 | [Firmware OTA over HTTPS and SD card](#4-firmware-ota-over-https-and-sd-card) | OTA partitions, TLS, health checks, rollback | [PDF](ESP32-S3_Secure%20FW%20OTA_SD%20Card%20Fallback.pdf) |

## Hardware and tools

- **Board:** Freenove ESP32-S3 WROOM on a breadboard, with an external LED and push button
- **Storage:** microSD card over SDMMC in 1-bit mode (projects 2 and 4)
- **Framework:** ESP-IDF v5.4.3
- **Environment:** VS Code with the ESP-IDF extension, on WSL (Ubuntu 24.04)

| Signal | GPIO | Used in |
|--------|------|---------|
| Button | 4 | Project 1; forces a rollback test in project 4 |
| LED | 21 | Project 1 |
| LED | 2 | Project 3 (REST server) |
| BOOT button | 0 | Project 4 (update trigger) |
| SDMMC CMD / CLK / D0 | 38 / 39 / 40 | Projects 2 and 4 |



## Author

Swathi Mudumbai
