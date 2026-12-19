# STM32 Logic Analyzer (Firmware)

Firmware biến board **STM32F103C8T6 (Blue Pill)** thành một bộ phân tích logic (Logic Analyzer) 8 kênh tốc độ cao, sử dụng **Timer + DMA (Circular Mode)** để lấy mẫu ở tần số **1 MSa/s** và truyền dữ liệu trực tiếp về máy tính qua **USB CDC** (Virtual COM Port).

---

## Tính năng chính

* **8 kênh đầu vào:** Đọc đồng thời trạng thái logic từ `PA0` đến `PA7` (cấu hình `Input` có trở kéo lên `GPIO_PULLUP`).
* **Tốc độ lấy mẫu 1 MSa/s:** Sử dụng **TIM2** (`Prescaler = 0`, `Period = 71` ở xung nhịp hệ thống 72 MHz) để kích hoạt yêu cầu DMA (`TIM_DMA_UPDATE`) chính xác mỗi 1 µs.
* **Bộ đệm vòng tròn (Circular DMA / Ping-Pong Buffer):** Sử dụng **DMA1 Channel 2** chép trực tiếp thanh ghi `GPIOA->IDR` vào mảng `rx_buffer[10000]` (10.000 bytes). Dữ liệu được truyền liên tục theo cơ chế Half-Transfer / Transfer-Complete (mỗi gói 5.000 bytes) mà không làm treo CPU.
* **Giao tiếp USB CDC tốc độ cao:** Truyền dữ liệu trực tiếp qua cổng USB trên chip STM32F103 (không cần mạch nạp/chuyển đổi USB-UART rời).
* **Tự động reset chân USB (Fix lỗi nhận diện Windows):** Tự động kéo chân `PA12` (USB D+) xuống mức thấp trong 50 ms khi khởi động (`SysInit`) để ép Windows nhận diện lại thiết bị, khắc phục triệt để lỗi *USB Device Not Recognized* phổ biến trên board Blue Pill.
* **Tín hiệu Self-Test tích hợp:** Tự động phát xung vuông **PWM 10 kHz (Duty cycle 50%)** tại chân `PB0` (`TIM3_CH3`) để bạn cắm nối tắt kiểm tra ngay với các kênh đo `PA0`–`PA7`.

---

## Sơ đồ chân kết nối (Pinout)

| Chân STM32 | Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **`PA0` – `PA7`** | Kênh đo tín hiệu (`CH0` – `CH7`) | `GPIO_MODE_INPUT`, `GPIO_PULLUP` |
| **`PB0`** | Ngõ ra xung Self-Test | PWM 10 kHz, 50% (`TIM3_CH3`) |
| **`PA11`** | USB D- | Kết nối cáp USB với máy tính |
| **`PA12`** | USB D+ | Tự động kéo xuống GND 50 ms lúc boot |
| **`GND`** | Mass chung | Bắt buộc nối chung GND với mạch cần đo |

> **Lưu ý:** Để test nhanh khi không có mạch ngoài, hãy nối dây từ chân **`PB0`** sang bất kỳ chân nào trong dải **`PA0` – `PA7`**.

---

## Cấu hình kỹ thuật (Clock & Peripherals)

* **SYSCLK:** 72 MHz (HSE 8 MHz × PLL 9).
* **USB Clock:** 48 MHz (PLL / 1.5).
* **TIM2 (Sampling Trigger):**
  * `Prescaler = 0`, `Period = 71` → Tần số ngắt/trigger DMA = `72 MHz / (0 + 1) / (71 + 1) = 1 MHz (1 MSa/s)`.
* **TIM3 (Self-Test PWM):**
  * `Prescaler = 71`, `Period = 99`, `Pulse = 50` → Tần số PWM = `10 kHz`, Duty cycle `50%`.
* **DMA:** `DMA1_Channel2` (`DMA_CIRCULAR`), ngắt `DMA1_Channel2_IRQn` với ưu tiên cao nhất (`0, 0`).
* **Buffer:** `LA_BUFFER_SIZE = 10000` bytes (truyền mỗi lần `5000` bytes qua `CDC_Transmit_FS`).

---

## Công cụ & Cách build / nạp code

1. **Phần mềm yêu cầu:**
   * **STM32CubeIDE**
   * **ST-Link V2** (hoặc mạch nạp tương đương)
2. **Các bước thực hiện:**
   * Clone repository này về máy:
     ```bash
     git clone [https://github.com/anphutran06-beep/Logic-Analyzer.git](https://github.com/anphutran06-beep/Logic-Analyzer.git)
     ```
   * Mở STM32CubeIDE → chọn **File → Import → General → Existing Projects into Workspace** và trỏ tới thư mục vừa clone.
   * Build project (`Ctrl + B`) và nạp xuống board STM32F103C8T6 (`Run` / `Debug`).
   * Cắm cáp Micro-USB từ board Blue Pill vào máy tính. Windows sẽ nhận diện thiết bị dạng **Virtual COM Port (USB Serial Device)**.
   * Mở phần mềm hiển thị dạng sóng trên máy tính (chọn đúng cổng COM của Blue Pill) để bắt đầu thu tín hiệu.
