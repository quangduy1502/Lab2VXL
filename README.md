# Lab 2 VXL - Timer Interrupt and LED Scanning

## Source code từng bài (Bài 1 → Bài 8)

| Bài | File | Nội dung |
| :--- | :--- | :--- |
| Bài 1 | [bai1.c](./bai1.c) | Quét 2 LED 7 đoạn hiển thị `1`, `2` (500 ms/LED trong ngắt TIM2) |
| Bài 2 | [bai2.c](./bai2.c) | Quét 4 LED 7 đoạn hiển thị `12:30` (500 ms/LED) + nhấp nháy 2 LED `DOT` (1 s) |
| Bài 3 | [bai3.c](./bai3.c) | Dùng hàm `update7SEG(index)` với mảng `led_buffer[4]` |
| Bài 4 | [bai4.c](./bai4.c) | Đổi chu kỳ quét 250 ms/LED (tần số quét 4 LED = 1 Hz) |
| Bài 5 | [bai5.c](./bai5.c) | Đồng hồ số `hour:minute` với `updateClockBuffer()` và `HAL_Delay(1000)` |
| Bài 6 | [bai6.c](./bai6.c) | Software timer (`timer0`) nhấp nháy LED đỏ `PA5` trong `main()` |
| Bài 7 | [bai7.c](./bai7.c) | Đồng hồ số dùng `timer0` (bỏ `HAL_Delay`), đưa `DOT` ra `main()` |
| Bài 8 | [bai8.c](./bai8.c) | Dùng 2 software timer (`timer0`, `timer1`), đưa `update7SEG()` ra `main()` |

## Project & Mô phỏng
- **STM32CubeIDE Project (bản hoàn chỉnh Bài 8):** `timer/`
- **Mạch mô phỏng Proteus:** `lab2.pdsprj`
