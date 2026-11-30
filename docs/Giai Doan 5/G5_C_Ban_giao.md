# Bàn giao Giai đoạn 5 — Thành viên C

**Phụ trách:** `data/patients_large.txt`, `tests/test_c.cpp`, kiểm thử Windows và ASan.

> **Cập nhật 30/11/2026:** dữ liệu lớn, test tái sinh/nạp-lưu và kết quả Linux ASan đã được merge trước đó. C đã chạy lại toàn bộ test và benchmark trên Windows, đồng thời hoàn tất `make test-asan` và ASan/UBSan trên bộ 10.000 bệnh nhân trong WSL Ubuntu.

## 1. Đã làm gì

| # | Việc theo phân công | Trạng thái |
|---|---|---|
| 1 | Windows: `mingw32-make`, `test-all`, `test-console` | **Đạt ngày 30/11/2026** trên Windows 11 Pro build 26200, MSYS2 GCC 16.2.0, GNU Make 4.4.1: `mingw32-make all test-all test-console`; toàn bộ test đạt, gồm test dữ liệu 10.000 và kiểm tra CRLF sau `.gitattributes` |
| 2 | ASan trên WSL | **Đạt ngày 30/11/2026** trên Ubuntu WSL 26.04.1 LTS, GCC 15.2.0: `make test-asan` thành công; không có sanitizer diagnostics |
| 3 | `data/patients_large.txt` (10.000 người, seed 2026, giờ đóng 480, thời lượng 5–15) | **Xong.** Tệp trong kho trước đó rỗng (0 byte); đã sinh bằng menu 2. Bảng phân bố ở mục 2 |
| 4 | Thêm vào `test_c.cpp`: sinh lại đúng tệp; nạp → lưu → nạp lại | **Xong** (hàm `checkLargeData`) |
| 5 | ASan với `patients_large.txt` qua menu 9 | **Xong** trên Linux (mục 3) |
| 6 | `make bench` trên Windows gửi B | **Đạt ngày 30/11/2026**: `mingw32-make bench MACHINE=windows_c`, 100 dòng đo (5 kích thước × 4 cấu hình × 5 lần); kết quả riêng của C trong `results/bench_windows_c.csv`. `results/bench_windows.csv` của B được giữ nguyên |

## 2. Bộ dữ liệu 10.000 bản ghi

Sinh bằng chương trình: menu 2 với `10000`, `480`, `5`, `15`, seed `2026`, rồi menu 8 lưu đầu vào. SHA-256 của tệp: `8f95a0ae111e0f219747aa17b3d59c495b8f2a2402953e7936627e353cd6d8ec`.

Phân bố theo khoa và mức ưu tiên:

| Khoa | Mức 0 (cấp cứu) | Mức 1 (dưới 6 hoặc từ 60 tuổi) | Mức 2 (thường) | Tổng |
|---|---:|---:|---:|---:|
| 1 — Nội | 355 | 1.630 | 1.307 | 3.292 |
| 2 — Nhi | 336 | 1.662 | 1.331 | 3.329 |
| 3 — Ngoại | 317 | 1.728 | 1.334 | 3.379 |
| **Tổng** | **1.008** (10,08%) | **5.020** (50,20%) | **3.972** (39,72%) | **10.000** |

Phút đến trung bình 237,5 (mọi bản ghi trong `[0, 480)`); thời lượng khám trung bình đúng 10,00 phút (miền 5–15). Mức 1 chiếm khoảng một nửa vì bộ sinh chọn tuổi đều trong 0–120 (lý thuyết: 90% không cấp cứu × 67/121 tuổi thuộc nhóm dưới 6 hoặc từ 60 ≈ 49,8%; đo được 50,20%); đây là giả định của mô hình, không phải phân bố thực tế.

## 3. Cách chạy và kết quả

| Máy | Hệ điều hành / compiler | Commit |
|---|---|---|
| Leader | macOS 26.5.2 arm64, Apple clang 16.0.0, GNU Make 3.81 | `8cdfbd1` + thay đổi của nhánh này |
| Docker | Linux 7.0 (linuxkit) aarch64, Ubuntu 24.04, GCC 13.3.0, GNU Make 4.3 | cùng nhánh |
| C | Windows 11 Pro build 26200, MSYS2 UCRT64 GCC 16.2.0, GNU Make 4.4.1, Git Bash | `8c32746` |
| C | Ubuntu 26.04.1 LTS trên WSL2, kernel 6.18.58.1-microsoft-standard-WSL2, GCC 15.2.0, GNU Make 4.4.1 | `72b18f3` |

```bash
make && make test-all && make test-console
make test-asan                         # Linux
# ASan + UBSan trên bộ 10.000 qua menu 9:
g++ -std=c++17 -Iinclude -fsanitize=address,undefined -fno-omit-frame-pointer -g src/*.cpp -o build/sim_asan
cp data/patients_large.txt <thư mục chạy>/data/patients_working.txt
printf '9\n\n<tệp kết quả>\n0\n<tệp working>\n' | ./build/sim_asan
```

| Kiểm tra | Mong đợi | macOS | Linux | Đạt |
|---|---|---|---|---|
| `make` | Không cảnh báo | Không cảnh báo | Không cảnh báo | Đạt |
| `make test-all` | Toàn bộ PASS | 33 nhóm PASS (A 12, B 4, C 5, Leader 12) | 33 nhóm PASS | Đạt |
| `make test-console` | Mọi ca đạt | 25 đạt, 0 chưa đạt | 25 đạt, 0 chưa đạt | Đạt |
| `make test-asan` | Không lỗi bộ nhớ | Không chạy được (ASan của Apple clang dừng lúc khởi động) | Đạt | Đạt (Linux) |
| ASan + UBSan, menu 9 trên `patients_large.txt` | Nạp đủ 10.000, không lỗi | — | Nạp 10.000/0 từ chối; `exit=0`; 0 dòng `ERROR`/`runtime error`/`LeakSanitizer`; 9,2 s | Đạt |
| Kết quả bản ASan so với bản `-O2` | Trùng từng byte | — | Trùng từng byte | Đạt |
| Bộ nhớ đỉnh, menu 9 trên 10.000, `-O2` | — | — | 4.980 KB (RSS); 33.468 KB khi bật ASan | Số đo |
| Test mới `large data 10000` | PASS | PASS | PASS | Đạt |
| `mingw32-make all test-all test-console` | Build và toàn bộ test đạt | — | — | **Đạt trên Windows** (33 nhóm unit test, 25/25 ca console; gồm `test-c` và test 10.000) |
| `mingw32-make bench MACHINE=windows_c` | 5 kích thước × 4 cấu hình × 5 lần | — | — | **100 dòng đo**, lưu `results/bench_windows_c.csv` |
| `make test-asan` trên WSL Ubuntu | ASan không phát hiện lỗi | — | **Đạt**; test Leader gồm bất biến dữ liệu 10.000, test console mẫu ASan đạt | Đạt |
| ASan + UBSan, menu 9 trên `patients_large.txt` trong WSL | Nạp 10.000, không báo lỗi sanitizer | — | Nạp 10.000/0 từ chối; 0 ASan/UBSan/LeakSanitizer diagnostics | Đạt |
| Bảng menu 9 WSL so với bản `-O2` | Khớp từng byte | — | `cmp` khớp | Đạt |

Kết quả bốn kịch bản trên 10.000 người (đầu ra menu 9, Linux; trùng bản ASan):

| Kịch bản | Mức 0 TB/max | Mức 1 TB/max | Mức 2 TB/max | Chờ TB chung | Chờ lớn nhất | Phút kết thúc |
|---|---|---|---|---|---:|---:|
| 1 phòng, bật ưu tiên | 1438,86 / 3064 | 11452,8 / 20063 | 26450,8 / 33559 | 16400,6 | 9854 | 34045 |
| 1 phòng, tắt ưu tiên | 16308,4 / 33557 | 16381,9 / 33545 | 16510,8 / 33520 | 16425,7 | 9855 | 34045 |
| 2 phòng, bật ưu tiên | 606,04 / 1343 | 5605,77 / 10025 | 13102,1 / 16750 | 8079,35 | 9712 | 17236 |
| 2 phòng, tắt ưu tiên | 8034,23 / 16629 | 8069,98 / 16621 | 8133,56 / 16614 | 8091,63 | 9719 | 17117 |

Ở bộ này giờ nhận chỉ 480 phút cho 10.000 người nên hệ thống quá tải nặng (chờ trung bình hàng chục nghìn phút); đây là **bộ thử tải** để kiểm đúng và hiệu năng, không mô tả một phòng khám thực tế. Kết quả vẫn cho thấy cùng xu hướng như bộ 180 người: bật ưu tiên kéo chờ mức 0 và 1 xuống mạnh và đẩy chờ mức 2 lên, chờ trung bình chung gần như không đổi; thêm phòng giảm chờ trung bình chung khoảng một nửa.

Test mới trong `tests/test_c.cpp` (`checkLargeData`): sinh lại với cùng cấu hình và so từng byte với `data/patients_large.txt`; nạp 10.000 bản ghi (0 bị từ chối); lưu rồi nạp lại; so từng trường ba lần (sinh, nạp, nạp lại) cho cả 10.000 người; kiểm miền phút đến, thời lượng, số thứ tự liên tục `1…10.000`; kiểm bảng phân bố ở mục 2.

## 4. Còn lại

- **Sinh và nạp dữ liệu vẫn O(N²)** trong `PatientStore::add` (xem chương Độ phức tạp trong báo cáo). Ở 10.000 người mất khoảng 0,9 s trên macOS; nhóm quyết định giữ nguyên để không đổi giao diện chung, ghi rõ là hạn chế đã biết.
