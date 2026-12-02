# Clinic Queue Simulator

Đề tài 6 — Mô phỏng hàng đợi khám bệnh bằng C++17, giao diện console trên Windows và macOS.

Tiếp nhận bệnh nhân, điều phối phòng khám, mô phỏng theo phút và thống kê thời gian chờ. So sánh 4 kịch bản trên cùng dữ liệu: 1 hoặc 2 phòng/khoa, có hoặc không ưu tiên.

## Bắt đầu nhanh

Cần trình biên dịch C++17 (g++ hoặc clang++) và `make` (Windows: MinGW-w64 và `mingw32-make`). Chạy lệnh từ thư mục gốc dự án.

```bash
make                       # build/clinic_simulator (Windows: mingw32-make)
make test-all              # unit test A, B, C, Leader với mô-đun thật
make test-console          # các kịch bản menu trong tests/console/
./build/clinic_simulator   # Windows: build\clinic_simulator.exe
```

Chạy không cần gõ menu, dùng kịch bản có sẵn (xóa hoặc di chuyển `data/patients_working.txt` trước nếu tệp này tồn tại):

```bash
./build/clinic_simulator < tests/console/leader_three_priority.in
```

Các lệnh make khác:

| Lệnh | Tác dụng |
| --- | --- |
| `make test-asan` | AddressSanitizer + UBSan; cần Linux/WSL (MinGW và Apple clang trên macOS 26 không chạy được) |
| `make bench MACHINE=macos` | Đo hiệu năng (-O2), ghi `results/bench_macos.csv`; `bench-quick` để thử nhanh |

## Quy tắc mô phỏng

- Có 3 chuyên khoa: Nội, Nhi, Ngoại. Chọn phòng đúng khoa có ít người chờ nhất; hòa thì chọn mã phòng nhỏ nhất. Không chuyển phòng sau khi xếp hàng.
- Ưu tiên: `0` cấp cứu; `1` người dưới 6 hoặc từ 60 tuổi; `2` thông thường. Tuổi hợp lệ 0–120; chuyên khoa được nhập riêng.
- Mỗi phòng có FIFO bằng danh sách liên kết và min-heap bằng mảng động, đều tự cài đặt. Khi bật ưu tiên, mức 0/1 vào heap, mức 2 vào FIFO; tắt ưu tiên thì tất cả vào FIFO.
- Heap so sánh theo mức ưu tiên → phút đến → số thứ tự. Phòng rảnh lấy heap trước FIFO; không gián đoạn ca đang khám.
- Mỗi phút: hoàn tất ca → tiếp nhận người đến → gọi người tiếp theo. Mặc định nhận bệnh trong phút 0–479, sau đó khám hết người còn lại.
- Mã bệnh nhân và số thứ tự phải duy nhất. Thời lượng khám là số phút nguyên dương. Dữ liệu sai phải báo lỗi.
- Thống kê chờ trung bình/lớn nhất theo mức ưu tiên, chờ trung bình chung, số người chờ lớn nhất và phút kết thúc ngày. Merge Sort tự cài để liệt kê thời gian chờ giảm dần, hòa theo số thứ tự tăng dần.
- `PatientStore` sở hữu bệnh nhân; hàng đợi, heap và phòng chỉ giữ con trỏ. Dọn các tham chiếu trước khi xóa kho; reset trạng thái khi chạy kịch bản mới.
- Không dùng container STL hoặc `sort`/`find` cho phần lõi; được dùng chuỗi và luồng nhập/xuất. FIFO thêm/lấy O(1); heap O(log n), riêng lần tăng mảng O(n); Merge Sort O(n log n).

## Dữ liệu

Tệp UTF-8, phân cách bằng `|`, có dòng tiêu đề:

```text
id|fullName|age|priority|specialtyId|ticketNumber|arrivalTime|serviceDuration
BN01|Nguyen Van An|30|2|1|1|0|5
```

| Tệp | Nội dung |
| --- | --- |
| `data/format_example.txt` | Ví dụ 5 bệnh nhân |
| `data/patients_sample.txt` | 30 bản ghi, phủ đủ khoa/mức ưu tiên, tuổi biên, nhiều người đến cùng phút và phút 479 |
| `data/patients_day.txt` | 180 bệnh nhân cho so sánh 4 kịch bản (menu 2, seed 2026, giờ đóng 480, thời lượng 5–15) |
| `data/patients_large.txt` | 10.000 bản ghi cho thực nghiệm hiệu năng (cùng tham số sinh); SHA-256 và phân bố trong [G5_C_Ban_giao](docs/g5/G5_C_Ban_giao.md) |
| `data/patients_working.txt` | Sinh ra khi thoát (mục 0); lần chạy sau tự nạp lại. Không commit |
| `tests/data/` | Dữ liệu nhỏ cho test (thiếu cấp cứu, dòng sai định dạng, 3 bệnh nhân) |

Dữ liệu sinh dùng seed để lặp lại được. Các kịch bản so sánh phải giữ nguyên đầu vào. Bộ sinh chọn tuổi đều trong 0–120 nên khoảng 48% bệnh nhân là mức 1; đây là giả định của mô hình, không phải phân bố thực tế.

## Menu console

Menu hiện không dấu để chạy đúng trên mọi console. Thứ tự gợi ý: `1` (hoặc `2`) → `3` → `5`/`6` → `7` → `9`.

| Mục | Ý nghĩa |
| --- | --- |
| 1 | Nạp bệnh nhân từ tệp; dòng sai định dạng bị từ chối và báo lỗi |
| 2 | Sinh dữ liệu ngẫu nhiên theo seed (cùng seed cho cùng kết quả) |
| 3 | Chọn số phòng mỗi khoa (1 hoặc 2), bật/tắt ưu tiên và khởi tạo; bắt buộc trước khi chạy, chạy lại thì reset |
| 4 | Tiếp nhận thêm một bệnh nhân: tự cấp số thứ tự, phút đến = phút hiện tại, xếp phòng ngay; bị từ chối thì nhập lại |
| 5 | Chạy đúng 1 phút rồi in trạng thái từng phòng |
| 6 | Chạy đến hết; hỏi có in từng phút không (y/n) và có ghi nhật ký từng phút ra tệp không (mặc định `results/log.txt`) |
| 7 | Xem phòng và thống kê chờ (trung bình/lớn nhất theo mức, chờ TB chung, hàng chờ lớn nhất, danh sách chờ giảm dần bằng Merge Sort) |
| 8 | Lưu dữ liệu đầu vào hoặc kết quả (kết quả vào `results/`) |
| 9 | So sánh 4 kịch bản trên cùng dữ liệu; in bảng gộp, lưu `results/comparison.txt`, rồi trả phiên về cấu hình trước đó |
| 0 | Lưu đầu vào vào `data/patients_working.txt` rồi thoát; mở lại là phiên mới |

Lần chạy đầu tự nạp `data/patients_working.txt` nếu tệp tồn tại; nếu chưa có thì bắt đầu với kho rỗng.

**Cách đọc kết quả:**

```text
Phut 0
Phong 1 (Noi): cho thuong=1, cho uu tien=0, dang kham=BN01, ket thuc=5
```

- `cho thuong`: số người trong hàng FIFO; `cho uu tien`: số người trong heap.
- `dang kham`: mã bệnh nhân đang khám; `ket thuc`: phút ca khám xong.
- Thống kê `Muc 0/1/2: bat dau, cho TB, cho max`: số người đã bắt đầu khám, thời gian chờ trung bình và lớn nhất (phút) của từng mức; mức chưa có ca khám hiện "Chua co du lieu".
- Nhật ký (menu 6) thêm dòng sự kiện mỗi phút: `Hoan tat: <mã> (phong p)` và `Goi kham: <mã> (phong p, cho w)`.

## Kết quả chính

Từ `results/comparison.txt` (180 người):

| Kịch bản | Chờ TB mức 0 / 1 / 2 | Chờ TB chung | Phút kết thúc |
| --- | --- | --- | --- |
| 1 phòng, bật ưu tiên | 5.5 / 18.49 / 168.16 | 77.75 | 723 |
| 1 phòng, tắt ưu tiên | 74.45 / 80.03 / 74.97 | 77.36 | 723 |
| 2 phòng, bật ưu tiên | 2.55 / 4.30 / 4.03 | 3.99 | 492 |
| 2 phòng, tắt ưu tiên | 2.55 / 5.03 / 3.34 | 4.07 | 492 |

Ưu tiên chuyển thời gian chờ từ mức 0/1 sang mức 2 mà gần như không đổi chờ TB chung; thêm phòng giảm chờ TB chung khoảng 95%. Với 2 phòng/khoa, hai chế độ chỉ khác nhau ở 5 lượt gọi vượt.

**Tái tạo** từ `data/patients_day.txt` (giờ đóng 480):

- `results/comparison.txt`: mục 1 nạp tệp → mục 9.
- `results/log_1phong_uutien.txt`: mục 1 nạp tệp → mục 3 (1 phòng/khoa, bật ưu tiên) → mục 6, không in từng phút, ghi nhật ký vào đường dẫn trên.

Số đo hiệu năng và bộ nhớ nằm ở `results/bench_*.csv` và `results/memory_macos.txt`; phân tích trong [báo cáo](docs/g6/G6_Bao_cao.md).

## Kiểm thử

- `tests/test_a.cpp`, `test_b.cpp`, `test_c.cpp`, `test_leader.cpp`: unit test từng thành viên (`make test-all`).
- `tests/console/`: kịch bản menu, mỗi ca gồm `<người>_<ca>.in` và `<người>_<ca>.expected`. Giả định chạy từ thư mục gốc với kho phiên ban đầu rỗng.
- `make test-console` chạy tất cả ca: script tạm cất `data/patients_working.txt` rồi trả lại khi xong, kiểm tra từng dòng trong `.expected` có xuất hiện đúng thứ tự trong đầu ra. Đầu ra mỗi ca nằm ở `build/console/<ca>.out`.
- `.gitattributes` giữ LF cho dữ liệu và kết quả đối chiếu từng byte, tránh lệch trên Windows khi `core.autocrlf=true`.

Môi trường đã kiểm chứng:

| Máy | Compiler | Kết quả |
| --- | --- | --- |
| macOS arm64 | Apple clang 16.0.0, GNU Make 3.81 | `make` không cảnh báo; `test-all` 33 nhóm PASS; `test-console` 25/25; `leaks` 0 rò rỉ; UBSan không lỗi; `comparison.txt` và `log_1phong_uutien.txt` sinh lại trùng từng byte. `test-asan` không chạy được (ASan lỗi lúc khởi động) |
| Linux arm64 (Docker, Ubuntu 24.04) | GCC 13.3.0, GNU Make 4.3 | `test-all` 33 nhóm PASS; `test-console` 25/25; `make test-asan` đạt; ASan + UBSan trên `patients_large.txt` qua menu 9: 0 lỗi |
| Windows 11 (MSYS2) | GCC 15.2.0 / 16.2.0, `mingw32-make` | `test-a`, `test-b`, `test-leader` và 25 ca console đạt; có `bench_windows.csv`. Chưa chạy lại sau khi thêm `.gitattributes` và test 10.000 |
| WSL Ubuntu | — | `make test-asan` chưa chạy trên WSL thật (Linux Docker đã đạt) |

Trên Windows: `mingw32-make`, rồi `build\clinic_simulator.exe < tests\console\leader_three_priority.in`. `make test-console` cần `sh` (có trong Git Bash/MSYS2).

## Cấu trúc thư mục

| Thư mục | Nội dung |
| --- | --- |
| `include/`, `src/` | Khai báo và cài đặt các mô-đun |
| `tests/` | Unit test, `tests/console/` (kịch bản menu), `tests/data/` (dữ liệu nhỏ cho test) |
| `data/` | Dữ liệu đầu vào |
| `results/` | Kết quả chính thức đã commit (bảng so sánh, nhật ký mẫu, số đo hiệu năng) |
| `docs/` | Kế hoạch, thiết kế, bàn giao từng giai đoạn (`g1`–`g6`), báo cáo và slide |

Phân công mô-đun:

| Thành viên | Mô-đun |
| --- | --- |
| Leader | Patient, SimulationConfig, Simulation, main và tích hợp |
| A | LinkedQueue, ClinicRoom; tổng hợp slide |
| B | PriorityHeap, Statistics, Merge Sort và thực nghiệm |
| C | PatientStore, FileIO, ConsoleUI, DataGenerator; tổng hợp báo cáo |

Mỗi người bàn giao code, kiểm thử và phần báo cáo của mình. Thay đổi giao diện header cần báo Leader.

## Tài liệu

- [Tổng quan 6 giai đoạn](docs/00_Tong_quan_6_giai_doan.md) · [Quy trình Git](docs/MEMBER_GIT_WORKFLOW.md)
- Giai đoạn 1 — Thiết kế: [tổng quan](docs/g1/G1_Tong_quan.md), [phân công](docs/g1/G1_Phan_cong.md); thiết kế [Leader](docs/g1/G1_Leader_Thiet_ke.md), [A](docs/g1/G1_A_Thiet_ke.md), [B](docs/g1/G1_B_Thiet_ke.md), [C](docs/g1/G1_C_Thiet_ke.md)
- Giai đoạn 2 — Cấu trúc dữ liệu: [tổng quan](docs/g2/G2_Tong_quan.md), [phân công](docs/g2/G2_Phan_cong.md), bàn giao trong `docs/g2/`
- Giai đoạn 3 — Chức năng cơ bản: [tổng quan](docs/g3/G3_Tong_quan.md), [phân công](docs/g3/G3_Phan_cong.md), bàn giao trong `docs/g3/`
- Giai đoạn 4 — Mô phỏng trọn ngày và so sánh: [tổng quan](docs/g4/G4_Tong_quan.md), [phân công](docs/g4/G4_Phan_cong.md), bàn giao trong `docs/g4/`
- Giai đoạn 5 — Kiểm thử và thực nghiệm: [tổng quan](docs/g5/G5_Tong_quan.md), [phân công](docs/g5/G5_Phan_cong.md), bàn giao trong `docs/g5/`
- Giai đoạn 6 — Hoàn thiện: [báo cáo](docs/g6/G6_Bao_cao.md) (kèm bản [Word](docs/g6/G6_Bao_cao.docx) và [PDF](docs/g6/G6_Bao_cao.pdf)), [slide](docs/g6/G6_Slide.pptx)
