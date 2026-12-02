# Bàn giao Giai đoạn 5 — Thành viên C

**Phụ trách:** `data/patients_large.txt`, `tests/test_c.cpp`, kiểm thử Windows và ASan.

> **Ai làm phần nào.** Phần C của giai đoạn 5 chưa được C nộp nên Leader làm bù các việc chạy được trên máy macOS và Docker (Linux). **Việc chạy trên Windows và WSL thật vẫn chưa có kết quả riêng của C**; mục 4 ghi rõ chỗ còn thiếu. Số đo Windows hiện có là của A và B (`G5_A_Ban_giao.md`, `G5_B_Ban_giao.md`, `results/bench_windows.csv`).

## 1. Đã làm gì

| # | Việc theo phân công | Trạng thái |
|---|---|---|
| 1 | Windows: `mingw32-make`, `test-all`, `test-console` | **Chưa có từ C.** A và B đã chạy trên Windows: `test-a`, `test-b`, `test-leader`, 25 ca console đạt. `test-c` lệch một phép so sánh tệp vì `CRLF` (xem mục 4); đã thêm `.gitattributes` để khắc phục, **chưa chạy lại trên Windows** |
| 2 | ASan trên WSL | **Thay bằng Docker Linux** (Ubuntu 24.04 arm64, GCC 13.3): `make test-asan` đạt; menu 9 trên `patients_large.txt` dưới ASan + UBSan: 0 lỗi (mục 3). **Chưa chạy trên WSL thật** |
| 3 | `data/patients_large.txt` (10.000 người, seed 2026, giờ đóng 480, thời lượng 5–15) | **Xong.** Tệp trong kho trước đó rỗng (0 byte); đã sinh bằng menu 2. Bảng phân bố ở mục 2 |
| 4 | Thêm vào `test_c.cpp`: sinh lại đúng tệp; nạp → lưu → nạp lại | **Xong** (hàm `checkLargeData`) |
| 5 | ASan với `patients_large.txt` qua menu 9 | **Xong** trên Linux (mục 3) |
| 6 | `make bench` trên Windows gửi B | Đã có `results/bench_windows.csv` (do B chạy trên máy Windows của B) |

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

- **Windows (C):** chạy `mingw32-make`, `mingw32-make test-all`, `mingw32-make test-console` trên nhánh đã merge và ghi kết quả; xác nhận `test-c` đạt sau khi có `.gitattributes`. Nếu Git trên máy C đã có tệp `data/*.txt` kiểu `CRLF`, cần `git rm --cached -r data results tests && git reset --hard` hoặc clone lại để Git áp dụng `.gitattributes`.
- **WSL (C):** chạy `make test-asan` trên WSL Ubuntu. Docker Linux đã cho kết quả đạt nên nhiều khả năng đạt, nhưng chưa phải WSL.
- **Sinh và nạp dữ liệu vẫn O(N²)** trong `PatientStore::add` (xem chương Độ phức tạp trong báo cáo). Ở 10.000 người mất khoảng 0,9 s trên macOS; nhóm quyết định giữ nguyên để không đổi giao diện chung, ghi rõ là hạn chế đã biết.
