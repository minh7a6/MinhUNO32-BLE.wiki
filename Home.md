Chào các bạn đến với wiki cho bo mạch MinhUNO32 BLE.

Mạch MinhUNO32 BLE sử dụng MCU STM32F103CBT6 từ STMicroelectronic được dùng trên các mạch như Maple Mini, tương thích với Arduino IDE. Ngoài ra, mạch được trang bị thêm module HM-11 rất thông dụng trong việc giao tiếp qua BLE (Bluetooth Low Energy) từ điện thoại, máy tính... đến MCU trên mạch. Trên mạch được tích hợp thêm cảm biến nhiệt độ MCP9808 từ Microchip và cảm biến gia tốc MPU6050 từ TDK Invensense qua cổng I2C.

Bảng so sánh giữa mạch phổ thông Arduino UNO và MinhUNO32 BLE

|	| Arduino UNO | MinhUNO32 BLE |
| --- | --- | --- |
| MCU |	Microchip ATmega328P | STMicroelectronics STM32F103CBT6 |
| Cấu trúc | 8-bit | 32-bit | 
| Tốc độ | 16MHz | 72Mhz |
| Bộ nhớ Flash | 32KB | 128KB |
| PWM Pins | 6 | 12 |
| Analog Input | 6 | 9 |
| Số cổng UART | 1 | 3 (cổng UART3 được dùng cho BLE) |
| Logic Level | 5V | 3.3V (cần module logic level converter cho kết nối với 5V)|
| Nguồn vào cho phép | 7 – 12V | 5.5 – 18V |
| Dòng xuất ra tối đa (5V) | 1A | 3A |
| Dòng xuất ra tối đa (3.3V) | 200mA | 500mA |
| Hỗ trợ Arduino IDE| Có | Có |
| Thư viện hỗ trợ | 100% | 95% |
| Tích hợp BLE | Không | Có (Module HM-11) |

MinhUNO32 BLE là bo mạch thích hợp cho bạn nào muốn sức mạnh của chip STM32F103 và sự tiện dụng của Arduino IDE. Ngoài ra, bo mạch này hoàn toàn open source nên tất cả các thiết kế đều được upload tại trang github này. Bo mạch này được thiết kế dựa trên bo mạch Maple Mini nên các bạn có thể sang trang:
https://github.com/leaflabs/maplemini
để lấy thiết kế và bootloader tại: https://github.com/rogerclarkmelbourne/STM32duino-bootloader . 
