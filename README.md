# Smart School Bus

Tôi xây dựng hệ thống điểm danh và hỗ trợ kiểm tra học sinh trên xe đưa đón bằng **STM32F407VET6** và **FreeRTOS**. Thẻ RFID ghi nhận lượt lên, xuống xe; trước khi kết thúc chuyến, người phụ trách phải xác nhận đã kiểm tra cuối xe bằng nút **CHECKED**. Trạng thái chuyến đi được lưu trên microSD để khôi phục sau khi khởi động lại.

## Quá trình phát triển

| Mốc trong repo | Nội dung | Thay đổi so với mốc trước |
| --- | --- | --- |
| [27/11/2026 — bản nguồn đầu tiên](https://github.com/nghlaren/SmartSchoolBus/tree/4c824b9) | Firmware STM32F407/FreeRTOS, đăng ký và thay thẻ, RESET CARDS, điểm danh, CHECKED, nhật ký SD/RTC/CRC32 và kiểm thử PC | Đưa mô hình và hướng dẫn build/debug lên repo. Giao diện tiếng Anh, ba nút SELECT/OK/CHECKED, bốn task và hàng đợi FreeRTOS. |
| [27/11/2026 — tài liệu hệ thống](https://github.com/nghlaren/SmartSchoolBus/commit/61279ba) | Bổ sung mô tả luồng chuyến đi, kiến trúc, hướng dẫn chuẩn bị SD và chạy test | Cập nhật cách trình bày README; không phải phiên bản firmware mới. |
| [01/12/2026 — hình ảnh và đấu dây](https://github.com/nghlaren/SmartSchoolBus/commit/492da42) | Bổ sung ảnh mô hình và sơ đồ đấu dây; ghi chú nguồn ST-LINK | Giúp tái lập phần cứng; các commit này không thay đổi firmware. |

[README đầy đủ của bản đầu tiên](https://github.com/nghlaren/SmartSchoolBus/blob/4c824b9/README.md) lưu các hướng dẫn và phạm vi ở thời điểm công bố.

## Chức năng chính

- Đăng ký, thay thẻ RFID và quản lý danh sách học sinh từ `STUDENTS.CSV`; RESET CARDS xóa liên kết đang dùng để đăng ký lại, giữ lịch sử UID trong log.
- Điểm danh lên/xuống xe, chống quét trùng và xác nhận xuống xe thủ công khi mất thẻ.
- Cảnh báo khi còn học sinh trên xe; yêu cầu kiểm tra cuối xe trước khi hoàn tất chuyến.
- Hiển thị trạng thái trên OLED SSD1306, phát cảnh báo bằng còi và thao tác bằng ba nút SELECT, OK, CHECKED.
- Ghi sự kiện kèm thời gian RTC và CRC32 vào thẻ SD; đọc lại nhật ký để khôi phục trạng thái.

## Kiến trúc

| Thành phần | Vai trò |
| --- | --- |
| RC522 | Đọc UID thẻ RFID qua SPI |
| STM32F407VET6 | Điều phối giao diện, nghiệp vụ điểm danh và ngoại vi |
| FreeRTOS | Bốn task ứng dụng: Trip, Keys, RFID, Sound |
| OLED SSD1306 và còi | Hiển thị trạng thái, phát cảnh báo |
| microSD và FatFs | Lưu danh sách học sinh, nhật ký sự kiện |
| RTC | Gắn thời gian cho bản ghi |

Luồng nghiệp vụ đi từ **READY → PICKUP → DROP OFF → CHECK BUS → ALL DONE**. Nếu còn học sinh hoặc chưa xác nhận kiểm tra cuối xe, hệ thống giữ trạng thái cảnh báo. Chi tiết thao tác, kết nối chân và định dạng file SD nằm trong [hướng dẫn CubeIDE](HUONG_DAN_CUBEIDE.md).

## Sơ đồ đấu dây

![Sơ đồ đấu dây Smart School Bus](docs/SmartSchoolBus_Wiring.png)

Chỉ nối dây 3V3 từ ST-LINK khi dùng ST-LINK cấp nguồn; ngắt dây này khi kit được cấp nguồn riêng.

## Cài đặt và nạp firmware

1. Clone repo vào đường dẫn không dấu, ví dụ `D:/Projects/SmartSchoolBus`.
2. Trong STM32CubeIDE, chọn **File → Import → Existing Projects into Workspace** và trỏ tới thư mục `SmartSchoolBus_STM32F407` có `.project` và `.cproject`.
3. Chọn cấu hình **Debug**, rồi **Clean** và **Build Project**.
4. Nạp file [`SmartSchoolBus_STM32F407.hex`](SmartSchoolBus_STM32F407.hex) bằng STM32CubeProgrammer hoặc debug file ELF vừa build qua ST-LINK.
5. Chép [`SD_CARD/STUDENTS.CSV`](SD_CARD/STUDENTS.CSV) vào thư mục gốc của thẻ SD trước khi vận hành.

Cấu hình phần cứng nằm trong `board.c`; project không cần tạo lại mã bằng CubeMX. Debug dùng `Debug/SmartSchoolBus_STM32F407.elf`, ST-LINK, SWD 100 kHz và Connect under reset. Nếu launch còn ánh xạ nguồn của máy cũ, bỏ ánh xạ đó và build lại tại đường dẫn mới.

Chép `STUDENTS.CSV` vào gốc thẻ SD; không dùng nhật ký chuyến thật làm dữ liệu mẫu.

## Kiểm thử

Bộ kiểm thử phần mềm trong [`Tests/`](SmartSchoolBus_STM32F407/Tests/) tập trung vào chuyển trạng thái chuyến đi, quản lý thẻ, danh sách CSV và nhật ký SD. Có thể chạy trên PC với Python 3 và GCC:

```bash
python SmartSchoolBus_STM32F407/Tests/run_tests.py
```

## Cấu trúc repo

| Đường dẫn | Nội dung |
| --- | --- |
| [`SmartSchoolBus_STM32F407/Core/`](SmartSchoolBus_STM32F407/Core/) | Nghiệp vụ, giao diện và driver phần cứng |
| [`SmartSchoolBus_STM32F407/Drivers/`](SmartSchoolBus_STM32F407/Drivers/) | STM32 HAL và CMSIS |
| [`SmartSchoolBus_STM32F407/Middlewares/`](SmartSchoolBus_STM32F407/Middlewares/) | FreeRTOS và FatFs |
| [`SmartSchoolBus_STM32F407/Tests/`](SmartSchoolBus_STM32F407/Tests/) | Kiểm thử phần mềm |
| [`SD_CARD/`](SD_CARD/) | Danh sách học sinh mẫu |
| [`docs/images/`](docs/images/) | Ảnh thực tế của mô hình |

## Phạm vi mô hình

Số học sinh được suy ra từ quét thẻ hoặc thao tác thủ công; chưa có cảm biến độc lập xác nhận người còn trong xe. Nút CHECKED ghi nhận việc xác nhận kiểm tra, không chứng minh mọi ghế đã được kiểm tra. Phần nguồn pin 5 V còn cần kiểm chứng trên phần cứng. Đây là mô hình học tập; các kiểm thử phần mềm không thay thế đánh giá an toàn trên xe thực tế.

Thư viện bên thứ ba giữ nguyên thông báo bản quyền và điều kiện sử dụng trong mã nguồn.
