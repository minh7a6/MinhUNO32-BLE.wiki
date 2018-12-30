Chào các bạn đến với wiki cho bo mạch MinhUNO32 BLE.

Mạch MinhUNO32 BLE sử dụng MCU STM32F103CBT6 từ STMicroelectronic được dùng trên các mạch như Maple Mini, tương thích với Arduino IDE. Ngoài ra, mạch được trang bị thêm module HM-11 rất thông dụng trong việc giao tiếp qua BLE (Bluetooth Low Energy) từ điện thoại, máy tính... đến MCU trên mạch. Trên mạch được tích hợp thêm cảm biến nhiệt độ MCP9808 từ Microchip và cảm biến gia tốc MPU6050 từ TDK Invensense qua cổng I2C.

Bảng thông số kỹ thuật MinhUNO32 BLE:

|	| MinhUNO32 BLE |
| --- | --- |
| MCU | STMicroelectronics STM32F103CBT6 |
| Cấu trúc | 32-bit | 
| Tốc độ tối đa | 72Mhz |
| SRAM | 20kB |
| Bộ nhớ Flash | 128kB |
| PWM Pins | 12 |
| Analog Input | 9 |
| Số cổng UART | 3 (cổng UART3 được dùng cho BLE) |
| Logic Level | 3.3V (cần module logic level converter cho kết nối với 5V)|
| Nguồn vào cho phép | 5.5 – 18V |
| Dòng xuất ra tối đa (5V) | 3A |
| Dòng xuất ra tối đa (3.3V) | 500mA |
| Hỗ trợ Arduino IDE| Có |
| Tích hợp BLE | Module HM-11 |
| Tích hợp IMU | TDK Invensense MPU-6050 |
| Tích hợp cảm biến nhiệt độ | Microchip MCP9808 |

MinhUNO32 BLE là bo mạch thích hợp cho bạn nào muốn sức mạnh của chip STM32F103 và sự tiện dụng của Arduino IDE. Ngoài ra, bo mạch này hoàn toàn open source nên tất cả các thiết kế đều được upload tại trang github này. Bo mạch này được thiết kế dựa trên bo mạch Maple Mini nên các bạn có thể sang trang:
https://github.com/leaflabs/maplemini
để lấy thiết kế và bootloader tại: https://github.com/rogerclarkmelbourne/STM32duino-bootloader . 
