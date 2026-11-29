# BÁO CÁO ĐỀ TÀI 6: MÔ PHỎNG HÀNG ĐỢI KHÁM BỆNH

**Môn:** Cấu trúc dữ liệu và giải thuật · **Ngôn ngữ:** C++17 · **Giao diện:** console (Windows, macOS, Linux)

| Vai trò | Họ tên | MSSV | Phần chính |
|---|---|---|---|
| Leader | `[điền họ tên]` | `[điền MSSV]` | Dữ liệu và cấu hình chung, mô phỏng, phân phòng, `main`, tích hợp |
| A | `[điền họ tên]` | `[điền MSSV]` | FIFO bằng danh sách liên kết, phòng khám |
| B | `[điền họ tên]` | `[điền MSSV]` | Heap, thống kê, Merge Sort, đo hiệu năng |
| C | `[điền họ tên]` | `[điền MSSV]` | Kho bệnh nhân, đọc/ghi tệp, sinh dữ liệu, menu |

Mã nguồn: kho Git của nhóm, nhánh `main`. Hướng dẫn biên dịch và chạy: `README.md`.

---

## Mục lục

1. Giới thiệu
2. Cơ sở lý thuyết
3. Phân công và đóng góp
4. Thiết kế tổng thể
5. Cấu trúc dữ liệu và giải thuật
6. Mô phỏng
7. Độ phức tạp
8. Chức năng và giao diện console
9. Kiểm thử
10. Thực nghiệm và đánh giá
11. Kết luận
12. Tài liệu tham khảo
- Phụ lục A: Bảng kiểm thử tổng hợp
- Phụ lục B: Hướng dẫn chạy lại các số đo

---

## 1. Giới thiệu

### 1.1. Bài toán

Một phòng khám có ba chuyên khoa (Nội, Nhi, Ngoại). Bệnh nhân đến theo từng phút trong giờ nhận bệnh, mỗi người có mã, tên, tuổi, mức ưu tiên, chuyên khoa và thời lượng khám. Chương trình phải tiếp nhận, cấp số thứ tự, xếp bệnh nhân vào phòng đúng khoa, gọi khám theo quy tắc ưu tiên, rồi thống kê thời gian chờ. Mục tiêu cuối cùng là trả lời hai câu hỏi trên **cùng một danh sách bệnh nhân**:

1. Bật ưu tiên thì ai được lợi, ai chịu thiệt?
2. Mở thêm phòng thì hiệu quả đến mức nào?

### 1.2. Mục tiêu

- Cài đặt thủ công các cấu trúc dữ liệu lõi: hàng đợi FIFO bằng danh sách liên kết, hàng ưu tiên bằng heap nhị phân trên mảng động, kho bệnh nhân bằng danh sách liên kết có thứ tự, và Merge Sort để lập báo cáo.
- Mô phỏng theo từng phút, có nhật ký, có thống kê chờ trung bình/lớn nhất theo mức ưu tiên.
- So sánh bốn kịch bản: 1 hoặc 2 phòng mỗi khoa, bật hoặc tắt ưu tiên.
- Kiểm thử đủ để tin kết quả, đo hiệu năng và bộ nhớ trên dữ liệu 10.000 bản ghi, đối chiếu với độ phức tạp lý thuyết.

### 1.3. Quy tắc nghiệp vụ đã chốt

| Nội dung | Quy tắc |
|---|---|
| Ưu tiên | Mức 0: cấp cứu. Mức 1: dưới 6 tuổi hoặc từ 60 tuổi trở lên. Mức 2: thông thường. Tuổi hợp lệ 0–120 |
| Chọn phòng | Trong đúng khoa, chọn phòng có ít người chờ nhất; hòa thì chọn mã phòng nhỏ nhất. Không chuyển phòng sau khi đã xếp hàng |
| Hàng của phòng | Bật ưu tiên: mức 0 và 1 vào heap, mức 2 vào FIFO. Tắt ưu tiên: tất cả vào FIFO |
| Gọi khám | Phòng rảnh lấy từ heap trước, rồi mới đến FIFO. Khóa heap: mức ưu tiên, phút đến, số thứ tự (đều tăng dần) |
| Không ngắt ca | Ca đang khám không bị ngắt dù cấp cứu mới đến |
| Giờ nhận | Nhận trong phút 0–479; sau đó khám hết người còn lại |
| Thời lượng khám | Số phút nguyên dương, có sẵn trước khi chạy để các kịch bản dùng cùng dữ liệu |
| Kiểm tra đầu vào | Mã và số thứ tự không trùng; sai kiểu hoặc sai miền thì báo lỗi, không thêm vào kho |

### 1.4. Ràng buộc kỹ thuật

Không dùng `vector`, `list`, `stack`, `queue`, `map`, `set`, `unordered_map`, `priority_queue`, `sort`, `find` của STL cho phần lõi. Chỉ dùng `string`, `iostream`, `fstream`. Mã chia thành nhiều cặp `.h`/`.cpp` trong `include/` và `src/`. Toàn bộ bộ nhớ động phải được giải phóng.

### 1.5. Hai điểm dễ nhầm

- **So sánh công bằng.** Bốn kịch bản dùng cùng danh sách bệnh nhân, cùng thời điểm đến, cùng thời lượng khám. Chỉ đổi chế độ ưu tiên hoặc số phòng; không sinh lại dữ liệu giữa các lần chạy.
- **Thời gian chờ khác thời gian chạy.** Thời gian chờ là số phút trong mô hình. Thời gian chạy là thời gian máy thực thi chương trình (ms). Hai đại lượng này được tách riêng ở chương 10.

---

## 2. Cơ sở lý thuyết

### 2.1. Hàng đợi FIFO bằng danh sách liên kết

Hàng đợi là cấu trúc "vào trước, ra trước". Danh sách liên kết đơn có hai con trỏ `front` và `rear` cho phép thêm ở cuối và lấy ở đầu đều trong O(1), không phải dịch phần tử. Đổi lại, mỗi phần tử tốn thêm một con trỏ và một lần cấp phát, và truy cập bộ nhớ kém liên tục hơn mảng. Hàng đợi trên mảng nếu dịch sau mỗi lần lấy sẽ tốn O(Q); mảng vòng thêm/lấy O(1) nhưng phải quản lý chỉ số vòng và tăng mảng khi đầy [1], [2].

### 2.2. Heap nhị phân và hàng ưu tiên

Heap nhị phân (min-heap) là cây nhị phân gần đầy lưu trên mảng: nút `i` có con ở `2i+1` và `2i+2`, cha ở `(i-1)/2`; khóa của cha luôn đứng trước khóa của con. Phần tử đứng đầu nằm ở gốc nên `peek` là O(1); `push` (sift-up) và `pop` (sift-down) đều đi theo một nhánh của cây có chiều cao ⌊log₂ n⌋ nên tốn O(log n). Cấu trúc này do Williams giới thiệu cùng thuật toán Heapsort [3], và Floyd cải tiến cách dựng heap [4]. Khi mảng đầy, ta cấp phát mảng gấp đôi và chép sang; một lần `push` như vậy tốn O(n), nhưng khấu hao trên nhiều lần `push` vẫn là O(1) cho phần tăng mảng [2].

Danh sách liên kết luôn sắp theo ưu tiên cũng cho `pop` O(1), nhưng `push` phải tìm chỗ chèn nên tốn O(n). Với hàng có nhiều người chờ, heap thắng ở thao tác thêm.

### 2.3. Merge Sort

Merge Sort chia đôi mảng, sắp từng nửa rồi trộn hai nửa đã sắp. Độ sâu đệ quy là log₂ m, mỗi tầng trộn tổng cộng m phần tử nên thời gian là O(m log m) trong mọi trường hợp. Khi trộn mà gặp khóa bằng nhau thì lấy phần tử của nửa trái trước, thuật toán **ổn định**. Chi phí là mảng phụ O(m) [1], [5]. Nhóm chọn Merge Sort (không chọn Quick Sort) vì cần bảo đảm O(m log m) ở cả trường hợp xấu và cần tính ổn định cho khóa phụ.

### 2.4. Mô phỏng theo bước thời gian rời rạc

Mô phỏng chạy theo đồng hồ nguyên (phút). Mỗi bước, hệ thống xử lý các sự kiện của đúng phút đó theo một thứ tự cố định để kết quả tất định: cùng dữ liệu và cùng cấu hình luôn cho cùng lịch khám. Đây là mô hình đơn giản hơn mô phỏng theo sự kiện, nhưng đủ cho bài toán và dễ kiểm chứng bằng tính tay.

---

## 3. Phân công và đóng góp

| Người | Phần mã | Giai đoạn 1–2 | Giai đoạn 3–4 | Giai đoạn 5 |
|---|---|---|---|---|
| **Leader** | `Patient`, `SimulationConfig`, `Simulation`, `main`, `Makefile` | Thiết kế tích hợp; cài `Simulation`; test cô lập | Menu tiếp nhận tay, `test-all`/`test-console`, bất biến trọn ngày; giải thích vì sao 2 phòng bật/tắt ưu tiên có lúc trùng kết quả | Tối ưu `Simulation` từ Θ(N²) xuống Θ(N); viết hộ `make bench`; nháp độ phức tạp |
| **A** | `LinkedQueue`, `ClinicRoom` | FIFO O(1), phòng có FIFO + heap | Snapshot phòng, đối chiếu nhật ký 60 phút với tính tay, kiểm tra không ngắt ca | Test 100.000 phần tử và 10.000 bệnh nhân; đo bộ nhớ; bảng kiểm thử tổng hợp |
| **B** | `PriorityHeap`, `Statistics`, Merge Sort | Heap mảng động; thống kê theo mức; Merge Sort | Nối danh sách chờ sắp xếp vào menu; tính tay 4 kịch bản | `bench.cpp`; biểu đồ; nhận xét hiệu năng |
| **C** | `PatientStore`, `FileIO`, `DataGenerator`, `ConsoleUI` | Kho, đọc/ghi, sinh dữ liệu có seed, menu | Nạp tự động, bộ mẫu 30 bản ghi, nhật ký từng phút, bảng gộp menu 9 | Bộ 10.000 bản ghi, test nạp–lưu–nạp, kiểm thử Windows và Linux |

Nguồn đóng góp chi tiết nằm trong các tệp bàn giao `docs/Giai Doan N/GN_*_Ban_giao.md` và lịch sử commit của kho. `[Mỗi thành viên rà lại bảng này và bổ sung đóng góp thực tế của mình trước khi nộp.]`

---

## 4. Thiết kế tổng thể

### 4.1. Sơ đồ mô-đun

```text
main
 ├─ PatientStore (C)      sở hữu toàn bộ bệnh nhân (danh sách liên kết có thứ tự)
 ├─ FileIO / DataGenerator (C)   đọc, ghi, sinh đầu vào có seed
 ├─ ConsoleUI (C)         menu, nhập liệu, hiển thị
 └─ Simulation (Leader)   dùng kho, cấu hình và đồng hồ
     ├─ Patient / SimulationConfig (Leader)   kiểm tra, phân loại, reset
     ├─ selectRoom        chọn phòng đúng khoa theo (số chờ, mã phòng)
     ├─ ClinicRoom (A)    mỗi phòng một đối tượng
     │   ├─ LinkedQueue (A)     FIFO thường
     │   └─ PriorityHeap (B)    hàng ưu tiên
     └─ Statistics + Merge Sort (B)   thống kê và báo cáo chờ
```

### 4.2. Cấu trúc dữ liệu chính

| Cấu trúc | Trường chính | Vai trò |
|---|---|---|
| `PatientInput` | `id`, `fullName`, `age`, `priority`, `specialtyId`, `ticketNumber`, `arrivalTime`, `serviceDuration` | Dữ liệu đầu vào, bất biến trong một lần mô phỏng |
| `Patient` | `PatientInput input`, `status`, `assignedRoomId`, `startTime`, `finishTime` | Đầu vào cộng trạng thái chạy. `status`: `NotArrived → Waiting → InService → Completed` |
| `PatientStore::Node` | `Patient patient`, `Node* next` | Một nút của kho, sắp theo `(arrivalTime, ticketNumber)` |
| `LinkedQueue::Node` | `Patient* patient`, `Node* next` | Nút FIFO; chỉ mượn con trỏ |
| `PriorityHeap` | `Patient** items_`, `size_`, `capacity_` | Mảng động các con trỏ |
| `ClinicRoom` | `LinkedQueue normal_`, `PriorityHeap priority_`, `Patient* current_` | Một phòng khám |
| `Statistics` | `PriorityStats[3]`, `RoomStats*`, `maxSystemWaiting_`, `completedCount_` | Thống kê chờ |

Thời gian chờ của một bệnh nhân: `startTime − arrivalTime`, chỉ tính khi `startTime ≥ 0`.

### 4.3. Quyền sở hữu bộ nhớ

| Thành phần | Sở hữu | Giải phóng |
|---|---|---|
| `PatientStore` | Mọi nút và `Patient` | Khi `clear()` hoặc hủy kho, sau khi các tham chiếu đã được dọn |
| `LinkedQueue` | Các nút hàng đợi | Xóa nút, không xóa bệnh nhân |
| `PriorityHeap` | Mảng `Patient*` | Xóa mảng, không xóa bệnh nhân |
| `ClinicRoom` | Hai hàng đợi | Reset hàng, bỏ con trỏ đang khám |
| `Simulation` | Mảng phòng | Dọn phòng trước khi kho bị hủy |
| Mảng báo cáo chờ | Mảng con trỏ | Bên gọi `delete[]`, không xóa bệnh nhân |

Quy ước then chốt: **chỉ `PatientStore` sở hữu bệnh nhân**; hàng đợi, heap và phòng chỉ giữ con trỏ. Nhờ vậy một bệnh nhân chỉ có một bản dữ liệu duy nhất, tránh trạng thái lệch giữa các mô-đun, và hàng đợi cho 20.000 người chỉ tốn khoảng 16 byte mỗi người (xem 10.6). Đổi lại phải bảo đảm đúng thứ tự giải phóng.

### 4.4. Định dạng tệp dữ liệu

Tệp UTF-8, phân cách bằng `|`, có dòng tiêu đề:

```text
id|fullName|age|priority|specialtyId|ticketNumber|arrivalTime|serviceDuration
BN01|Nguyen Van An|30|2|1|1|0|5
```

Dòng sai định dạng bị từ chối và báo số dòng; các dòng đúng vẫn được nạp. Tệp CRLF cũng được nạp đúng.

Bộ dữ liệu của dự án:

| Tệp | Số bản ghi | Mục đích |
|---|---:|---|
| `data/format_example.txt` | 5 | Ví dụ định dạng và tính tay |
| `data/patients_sample.txt` | 30 | Mẫu phủ đủ khoa, mức ưu tiên, tuổi biên (0, 5, 6, 59, 60, 120), nhiều người đến cùng phút, phút 479 |
| `data/patients_day.txt` | 180 | So sánh bốn kịch bản (seed 2026) |
| `data/patients_large.txt` | 10.000 | Thực nghiệm quy mô lớn (seed 2026, giờ đóng 480, thời lượng 5–15) |

---

## 5. Cấu trúc dữ liệu và giải thuật

### 5.1. Hàng đợi FIFO (`LinkedQueue`) — A

```text
enqueue(p):                         // p khác nullptr
    n = Node{p, nullptr}
    Nếu rear == nullptr: front = rear = n
    Ngược lại: rear.next = n; rear = n
    size += 1

dequeue():
    Nếu front == nullptr: trả nullptr
    n = front; front = n.next
    Nếu front == nullptr: rear = nullptr
    p = n.patient; xóa n; size -= 1; trả p
```

Cả hai thao tác O(1). Hủy hoặc `clear` duyệt và xóa từng nút, O(Q), không xóa `Patient`.

### 5.2. Heap ưu tiên (`PriorityHeap`) — B

Khóa so sánh `comesBefore(a, b)`: `(priority, arrivalTime, ticketNumber)` theo thứ tự từ điển, tăng dần. Vì ba khóa này duy nhất theo từng bệnh nhân (số thứ tự không trùng) nên thứ tự là toàn phần, kết quả tất định.

```text
push(p):
    Nếu size == capacity: grow()
    items[size] = p; size += 1; siftUp(size-1)

siftUp(i):
    Khi i > 0 và items[i] đứng trước items[cha(i)]:
        đổi chỗ với cha; i = cha(i)

pop():
    Nếu rỗng: trả nullptr
    top = items[0]; size -= 1
    Nếu size > 0: items[0] = items[size]; siftDown(0)
    trả top

siftDown(i):
    best = i
    Với mỗi con c của i còn trong size: nếu items[c] đứng trước items[best] thì best = c
    Nếu best == i: dừng
    đổi chỗ i với best; tiếp tục từ best

grow():
    Kiểm tra sức chứa mới không tràn và dương
    Cấp phát mảng gấp đôi, chép size con trỏ
    Chỉ sau khi cấp phát thành công mới xóa mảng cũ
```

`grow()` cấp phát mảng mới trước, chỉ xóa mảng cũ khi thành công, nên nếu cấp phát thất bại thì heap cũ vẫn hợp lệ và không mất bệnh nhân.

### 5.3. Phòng khám (`ClinicRoom`) — A

Mỗi phòng có một `LinkedQueue` và một `PriorityHeap`.

```text
enqueue(p, usePriority):
    Nếu usePriority và p.priority ∈ {0, 1}: heap.push(p)
    Ngược lại: fifo.enqueue(p)

startNext(minute, usePriority):
    Nếu đang bận: trả nullptr
    p = (usePriority ? heap.pop() : nullptr)
    Nếu p == nullptr: p = fifo.dequeue()
    Nếu p == nullptr: trả nullptr
    p.status = InService; p.startTime = minute; p.finishTime = minute + p.serviceDuration
    current = p; trả p

finishIfDue(minute):
    Nếu current != nullptr và current.finishTime == minute:
        current.status = Completed; p = current; current = nullptr; trả p
    trả nullptr
```

Hàm `startNext` ghi `finishTime` ngay lúc bắt đầu; trạng thái chỉ chuyển `Completed` khi mô phỏng xử lý đến mốc đó. Vì không có phép nào ngắt ca đang khám nên quy tắc "không ngắt ca" được bảo đảm bằng cấu trúc: phòng bận thì `startNext` trả `nullptr`.

### 5.4. Kho bệnh nhân (`PatientStore`) — C

Danh sách liên kết đơn, sắp theo `(arrivalTime, ticketNumber)` tăng dần. `add` kiểm tra mã trùng (`findById`), số thứ tự trùng (`containsTicket`), rồi chèn đúng vị trí. Lỗi thì kho không đổi. Chọn danh sách liên kết vì giữ **địa chỉ `Patient` ổn định** (các con trỏ trong hàng đợi không bị vô hiệu khi kho lớn thêm), và vì kho đã có thứ tự theo thời gian đến nên mô phỏng có thể duyệt một chiều.

So sánh với phương án mảng: mảng cho truy cập theo chỉ số O(1) nhưng khi tăng mảng, địa chỉ `Patient` đổi và làm hỏng mọi con trỏ đang giữ; mảng con trỏ tránh được điều đó nhưng khác header đã chốt. Điểm yếu của phương án đã chọn là `add` tốn O(N) (duyệt kiểm tra trùng và tìm chỗ chèn), nên nạp N bản ghi tốn O(N²). Điều này được đo ở chương 10.

### 5.5. Thống kê và Merge Sort (`Statistics`) — B

Mỗi lần một bệnh nhân bắt đầu khám, `recordStart` cộng một lần vào mức ưu tiên gốc của người đó: số người đã bắt đầu, tổng chờ, chờ lớn nhất. Mức chưa có ai bắt đầu thì hiển thị "Chua co du lieu" thay vì chia cho 0.

Báo cáo danh sách chờ giảm dần:

```text
makeSortedWaitReport(store, count):
    Duyệt kho đếm m người có startTime ≥ 0
    Nếu m == 0: count = 0; trả nullptr
    Cấp phát mảng con trỏ cỡ m và mảng phụ cỡ m
    Duyệt kho điền mảng
    mergeSort(0, m-1)
    Giải phóng mảng phụ; trả mảng

mergeSort(l, r):
    Nếu l ≥ r: dừng
    mid = l + (r-l)/2
    mergeSort(l, mid); mergeSort(mid+1, r)
    Trộn hai nửa vào mảng phụ rồi chép về
    // khi trộn: lấy người chờ lâu hơn; bằng chờ thì ticket nhỏ hơn;
    // khóa bằng hoàn toàn thì lấy nửa trái (ổn định)
```

Mảng kết quả chỉ chứa con trỏ `const Patient*` mượn từ kho; bên gọi `delete[]` mảng và không xóa bệnh nhân.

### 5.6. So sánh các phương án cấu trúc dữ liệu

| Nhu cầu | Phương án chọn | Phương án khác | Lý do chọn |
|---|---|---|---|
| Hàng thường | Danh sách liên kết (con trỏ `front`, `rear`) | Mảng dịch; mảng vòng | Thêm/lấy O(1), không dịch phần tử, không cần quản lý tăng mảng. Chấp nhận chi phí con trỏ và cấp phát từng nút |
| Hàng ưu tiên | Min-heap trên mảng động | Danh sách liên kết luôn sắp theo ưu tiên | Heap: thêm/lấy O(log n); danh sách sắp: thêm O(n) vì phải tìm chỗ. Heap lưu liên tục, cache tốt hơn |
| Kho bệnh nhân | Danh sách liên kết sắp theo thời gian đến | Mảng đối tượng; mảng con trỏ | Địa chỉ ổn định; duyệt một chiều cho mô phỏng. Điểm yếu: `add` O(N) |
| Sắp xếp báo cáo | Merge Sort tự cài | Quick Sort; Insertion Sort | Bảo đảm O(m log m) và ổn định. Quick Sort xấu nhất O(m²); Insertion Sort O(m²) |
| Liên kết bệnh nhân–hàng đợi | Con trỏ `Patient*` | Sao chép `Patient` vào từng hàng | Một bản dữ liệu duy nhất, không lệch trạng thái, tiết kiệm bộ nhớ (8 byte so với 104 byte) |

---

## 6. Mô phỏng

### 6.1. Mô hình thời gian

Mô phỏng chạy theo từng phút nguyên, bắt đầu từ phút 0. Phòng khám nhận bệnh trong `[0, closingTime)`, mặc định 0–479. Sau giờ đóng, mô phỏng vẫn chạy tiếp cho đến khi không còn ai chờ hoặc đang khám.

### 6.2. Một bước mô phỏng (`Simulation::step`)

Tại phút `t = nextMinute()`, theo thứ tự cố định:

1. **Hoàn tất ca.** Mỗi phòng gọi `finishIfDue(t)`; mỗi ca vừa xong được tính một lần vào bộ đếm hoàn tất.
2. **Nhận người đến.** Những người `NotArrived` có `arrivalTime == t`, theo số thứ tự tăng dần.
3. **Xếp hàng.** Với từng người, chọn phòng đúng khoa (ít người chờ nhất, hòa thì mã nhỏ nhất) rồi đưa vào hàng **ngay**, trước khi chọn phòng cho người kế tiếp. Nhờ vậy hai người đến cùng phút được chia đều cho hai phòng.
4. **Quan sát hàng chờ** (để lấy cực đại số người chờ trước khi có ai được gọi).
5. **Gọi khám.** Mỗi phòng rảnh gọi `startNext`; nếu có người thì ghi thống kê bắt đầu đúng một lần.
6. **Quan sát lại** hàng chờ rồi tăng đồng hồ lên `t + 1`.

```text
initialize(cấu hình):
    Kiểm tra cấu hình và toàn bộ đầu vào; lỗi thì trả false, không đổi trạng thái cũ
    Dọn tham chiếu cũ, reset bệnh nhân, tạo và cấu hình phòng, reset thống kê
    nextMinute = 0; arrivalCursor = nullptr

step():
    Nếu chưa initialize hoặc isFinished(): trả false
    t = nextMinute
    Với từng phòng: nếu finishIfDue(t) trả người thì recordCompletion()
    Với từng người chưa đến có arrivalTime == t (đi tiếp từ arrivalCursor, ticket tăng dần):
        i = selectRoom(khoa); enqueue vào phòng i; status = Waiting
    observeAllQueues()
    Với từng phòng: p = startNext(t, usePriority); nếu p thì recordStart(*p)
    observeAllQueues()
    nextMinute = t + 1; trả true
```

`isFinished()` đúng khi đã qua giờ đóng, số người hoàn tất bằng số người trong kho và không phòng nào còn bận hay còn hàng.

**Tiếp nhận tay từ menu** (`admit`): số thứ tự mới là số lớn nhất cộng 1, phút đến là phút sắp xử lý, người mới được xếp phòng ngay bằng đúng hàm chọn phòng của bước 3. Phút từ `closingTime` trở đi bị từ chối.

### 6.3. Ví dụ chạy tay: một phòng, ba người

Bật ưu tiên, ba người cùng khoa:

| Người | Mức | Đến | Thời lượng |
|---|---:|---:|---:|
| BN01 | 2 (thường) | 0 | 5 |
| BN02 | 2 (thường) | 1 | 5 |
| BN03 | 0 (cấp cứu) | 2 | 5 |

| Phút | Diễn biến |
|---|---|
| 0 | BN01 đến, vào FIFO rồi được gọi ngay; dự kiến xong phút 5 |
| 1 | BN02 đến, chờ trong FIFO |
| 2 | BN03 đến, chờ trong heap; BN01 **không bị ngắt** |
| 5 | Xong BN01; phòng lấy từ **heap trước** nên gọi BN03 (xong phút 10) |
| 10 | Xong BN03; gọi BN02 từ FIFO (xong phút 15) |
| 15 | Xong BN02 |

| Thứ tự khám | Người | Bắt đầu | Kết thúc | Chờ |
|---:|---|---:|---:|---:|
| 1 | BN01 | 0 | 5 | 0 |
| 2 | BN03 | 5 | 10 | 3 |
| 3 | BN02 | 10 | 15 | 9 |

Chờ lần lượt 0/9/3 theo thứ tự BN01/BN02/BN03. **Tắt ưu tiên** trên cùng đầu vào: BN01 khám 0–5, BN02 khám 5–10, BN03 khám 10–15; chờ lần lượt 0/4/8. Cả hai kết quả này được kiểm bằng test tự động (`scenario rooms=1 priority=1 … waits=0/9/3` và `priority=0 … waits=0/4/8`), khớp với tính tay.

### 6.4. Vì sao hai phòng bật/tắt ưu tiên có lúc cho kết quả giống hệt

Gọi một lần gọi khám là **vượt** nếu lúc gọi, cùng phòng còn một người đến trước (theo phút đến rồi số thứ tự) mà chưa được gọi. Khi tắt ưu tiên thì không bao giờ có vượt. Nếu cả ngày ở chế độ bật ưu tiên cũng không có lần vượt nào thì mỗi phòng gọi đúng người mà chế độ tắt sẽ gọi; vì chọn phòng chỉ phụ thuộc số người chờ nên trạng thái hai chế độ giống nhau ở mọi phút và lịch khám trùng từng người.

| Số người (seed 2026) | Phòng/khoa | Số cặp vượt | Lịch bật = lịch tắt |
|---|---|---:|---|
| 120 | 1 | 38 | Không |
| 120 | 2 | 0 | **Có** |
| 150 | 1 | 267 | Không |
| 150 | 2 | 0 | **Có** |
| 180 | 1 | 695 | Không |
| 180 | 2 | 5 | Không |

Với 180 người và 2 phòng/khoa, chỉ có 5 cặp vượt nên hai chế độ gần như trùng; đây là lý do ở bảng 10.2 hai dòng "2 phòng" chỉ khác nhau nhẹ.

---

## 7. Độ phức tạp

Ký hiệu: `N` số bệnh nhân; `R` tổng số phòng; `q` độ dài hàng của một phòng; `H` số phần tử trong heap; `m` số người đã bắt đầu khám; `T` số phút mô phỏng (từ 0 đến phút kết thúc ngày).

### 7.1. Từng thao tác

| Thao tác | Thời gian | Ghi chú |
|---|---|---|
| FIFO thêm / lấy / `peek` | O(1) | Hai con trỏ `front`, `rear` |
| Heap `push` / `pop` | O(log H) | Khi tăng mảng, một lần `push` là O(H); khấu hao O(1) cho phần tăng |
| `PatientStore::add` (kiểm tra trùng, tìm chỗ chèn) | O(N) | Duyệt danh sách |
| Nạp / sinh N bản ghi vào kho | O(N²) | N lần `add` |
| Ghi N bản ghi ra tệp | O(N) | |
| Chọn phòng cho một người | O(R) | Duyệt các phòng cùng khoa |
| Hoàn tất ca, gọi khám ở mọi phòng (một phút) | O(R) cộng chi phí lấy hàng | |
| Tìm người đến trong một phút | O(1 + số người đến), khấu hao | Con trỏ `arrivalCursor_` đi một chiều; tổng cả ngày O(N + T) |
| `isFinished()` | O(R) | So `completedCount()` với `size()` rồi kiểm phòng |
| `lastFinishMinute()` | O(N) | Gọi một lần sau khi chạy xong |
| Báo cáo chờ bằng Merge Sort | O(N + m log m) | Mảng phụ O(m); ngăn xếp đệ quy O(log m) |
| **Mô phỏng cả ngày** | **O(T·R + N·(R + log q))** | |
| Bộ nhớ | O(N) | Một nút cho mỗi bệnh nhân; hàng, heap, phòng chỉ giữ con trỏ |

### 7.2. Quan hệ giữa T và N, và vì sao không phải O(log n)

Giờ nhận cố định (480 phút) và thời lượng khám mỗi người cố định (5–15 phút) nên khi N lớn, hàng đợi dồn lại và phút kết thúc `T` tăng tỉ lệ với N (xấp xỉ tổng thời lượng một khoa chia cho số phòng của khoa đó). Với R cố định, thời gian mô phỏng sau tối ưu là **Θ(N)**. Hai phòng mỗi khoa chỉ làm `T` giảm khoảng một nửa chứ không đổi bậc tăng.

Dùng heap chỉ làm cho **một lần** gọi khám từ heap tốn O(log q). Toàn chương trình còn phải đi qua `T` phút, mỗi phút làm việc ở mọi phòng, và mỗi người phải được tiếp nhận, xếp hàng, gọi khám, thống kê. Vì vậy chặn dưới của toàn chương trình là Θ(N), không phải O(log n).

### 7.3. Tối ưu đã làm ở giai đoạn 5

Bản giai đoạn 4 mỗi phút duyệt lại cả kho hai lần:

- `assignArrivals` duyệt từ đầu kho để tìm người có phút đến bằng phút hiện tại;
- `isFinished` duyệt kho để kiểm mọi người đã `Completed`.

Mỗi lần là O(N) nên cả ngày là O(T·(N + R)) = Θ(N²) khi `T ∝ N`. Bản hiện tại thay bằng:

- **Con trỏ `arrivalCursor_`**: nút cuối cùng có phút đến nhỏ hơn phút đang xử lý. Kho đã sắp theo `(arrivalTime, ticketNumber)` nên chỉ cần đi một chiều. Người tiếp nhận tay (`admit`) có phút đến bằng phút hiện tại và số thứ tự lớn nhất nên luôn nằm sau con trỏ, không bao giờ bị bỏ sót. `initialize()` đặt lại con trỏ.
- **Bộ đếm `completedCount()`**: mỗi người được `recordCompletion()` đúng một lần, nên "mọi người đã `Completed`" tương đương "số hoàn tất bằng số người trong kho".

Giả định của tối ưu: kho không bị xóa hay nạp lại khi một phiên đang chạy mà chưa `initialize` lại. Giả định này đã đúng sẵn với phòng và hàng đợi, và `ConsoleUI` giữ được nó vì menu 1 (nạp) và menu 2 (sinh) từ chối khi phiên đã khởi tạo. Phép tối ưu **không đổi kết quả**: mã băm của (phút bắt đầu, mã phòng) của từng bệnh nhân giống hệt trước và sau ở 20 điểm đo (5 kích thước × 4 cấu hình); `results/comparison.txt` và `results/log_1phong_uutien.txt` sinh lại trùng từng byte.

### 7.4. Chỗ nghẽn còn lại

Sinh và nạp dữ liệu là O(N²) vì `PatientStore::add` duyệt danh sách ba lần mỗi bản ghi (`findById`, `containsTicket`, tìm vị trí chèn). Đây là điểm yếu đã biết của lựa chọn danh sách liên kết (mục 5.4); số đo ở chương 10 cho thấy ở N = 20.000 phần này chiếm phần lớn thời gian của cả chương trình, gấp hàng trăm lần mô phỏng.

---

## 8. Chức năng và giao diện console

Menu không dấu để chạy đúng trên mọi console. Thứ tự dùng thường gặp: `1` (hoặc `2`) → `3` → `5`/`6` → `7` → `9`.

| Mục | Chức năng |
|---|---|
| 1 | Nạp bệnh nhân từ tệp; dòng sai định dạng bị từ chối và báo số dòng |
| 2 | Sinh dữ liệu ngẫu nhiên theo seed (cùng seed cho cùng kết quả) |
| 3 | Chọn số phòng mỗi khoa (1 hoặc 2), bật/tắt ưu tiên và khởi tạo; chạy lại thì reset |
| 4 | Tiếp nhận thêm một bệnh nhân: tự cấp số thứ tự, phút đến là phút hiện tại, xếp phòng ngay; bị từ chối thì nhập lại |
| 5 | Chạy đúng một phút rồi in trạng thái từng phòng |
| 6 | Chạy đến hết; hỏi có in từng phút và có ghi nhật ký ra tệp không |
| 7 | Xem phòng và thống kê: chờ trung bình/lớn nhất theo mức, chờ trung bình chung, hàng chờ lớn nhất, danh sách chờ giảm dần (Merge Sort) |
| 8 | Lưu dữ liệu đầu vào hoặc kết quả |
| 9 | So sánh 4 kịch bản trên cùng dữ liệu, lưu `results/comparison.txt`, rồi trả phiên về cấu hình cũ |
| 0 | Lưu đầu vào vào `data/patients_working.txt` rồi thoát; mở lại là phiên mới |

Cách đọc một dòng trạng thái:

```text
Phut 0
Phong 1 (Noi): cho thuong=1, cho uu tien=0, dang kham=BN01, ket thuc=5
```

`cho thuong` là số người trong FIFO, `cho uu tien` là số người trong heap, `dang kham` là mã người đang khám, `ket thuc` là phút ca khám xong.

**Hình 8.1** Menu chính (Windows, cmd): ![Menu chính](../Giai%20Doan%203/img/a_menu.png)

**Hình 8.2** Nạp dữ liệu từ tệp: ![Nạp dữ liệu](../Giai%20Doan%203/img/a_nap_du_lieu.png)

**Hình 8.3** Tiếp nhận một bệnh nhân (xếp phòng ngay): ![Tiếp nhận](../Giai%20Doan%203/img/a_tiep_nhan.png)

**Hình 8.4** Thống kê chờ theo mức ưu tiên ở phút 29 (menu 7): ![Thống kê](../Giai%20Doan%203/img/a_thong_ke.png)

**Hình 8.5** So sánh 4 kịch bản (menu 9) trên `patients_day.txt`: ![So sánh](../Giai%20Doan%204/img/a_menu9.png)

**Hình 8.6** Lưu dữ liệu và thoát: ![Lưu thoát](../Giai%20Doan%203/img/a_luu_thoat.png)

**Hình 8.7** Lưu đồ một bước mô phỏng: ![Lưu đồ](../Giai%20Doan%204/img/a_so_do_1_phut.png)

---

## 9. Kiểm thử

### 9.1. Chiến lược

Kiểm thử chia bốn lớp, mỗi lớp bắt một loại lỗi khác nhau:

1. **Kiểm thử đơn vị từng mô-đun** (`tests/test_a.cpp`, `test_b.cpp`, `test_c.cpp`, `test_leader.cpp`) với mô-đun thật, không dùng đối tượng giả.
2. **Kiểm thử cô lập của Leader** (`make test-leader-isolated`): chạy `Simulation` với phụ thuộc giả để tách lỗi của mô phỏng khỏi lỗi của các mô-đun khác.
3. **Kiểm thử kịch bản console** (`tests/console/*.in` so với `*.expected` từng ký tự): 25 kịch bản, kiểm cả đường dùng thật qua menu.
4. **Kiểm tra bất biến trọn ngày**: với ngày 180 người và ngày 10.000 người, mỗi bốn cấu hình, kiểm tra đủ người, không khám trước khi đến, `finish = start + thời lượng`, đúng khoa, không chồng ca trong một phòng, đúng thứ tự khi tắt ưu tiên, và thống kê khớp tính lại từ từng người.

Hai kỹ thuật tăng độ tin cậy:

- **Đối chiếu tính tay.** Ví dụ ba người (mục 6.3) và bộ năm người (`data/format_example.txt`, chờ trung bình chung 8,4 / 8,4 / 3,2 / 3,2 ở bốn kịch bản) được tính tay trước khi code, rồi dùng làm kết quả mong đợi.
- **Đột biến thử.** Thử cố ý làm hỏng mã (đổi `<` thành `<=` ở `arrivalCursor_`) để xem test có bắt được không; `test-leader` hỏng ngay ở nhóm `scenarios`, chứng tỏ test đủ nhạy.

### 9.2. Kết quả tổng hợp

| Lệnh | Mong đợi | macOS arm64 (Apple clang 16) | Linux arm64 (GCC 13.3, Docker) |
|---|---|---|---|
| `make` | Không cảnh báo (`-Wall -Wextra -Wpedantic`) | Không cảnh báo | Không cảnh báo |
| `make test-all` | Toàn bộ nhóm PASS | 33 nhóm PASS (A 12, B 4, C 5, Leader 12) | 33 nhóm PASS |
| `make test-console` | Mọi ca đạt | 25 / 25 | 25 / 25 |
| `make test-asan` | Không lỗi bộ nhớ | **Không chạy được**: ASan của Apple clang dừng ngay lúc khởi động, chưa chạy tới mã của nhóm | **Đạt** |
| `leaks --atExit` (menu 9, `patients_day.txt`) | 0 rò rỉ | 0 rò rỉ | — |
| UBSan (menu 9, `patients_day.txt`) | Không lỗi | Không lỗi | — |
| ASan + UBSan trên `patients_large.txt` (10.000, menu 9) | Không lỗi | — | Xem mục 10.7 |

Kết quả trên Windows (MSYS2, GCC 15.2/16.2) do thành viên A, B, C chạy ở giai đoạn 5: `test-a`, `test-b`, `test-leader` và 25 ca console đạt. Riêng `test-c` trên Windows từng lệch một phép so sánh tệp vì Git đổi `LF` thành `CRLF` ở `data/patients_day.txt`; nguyên nhân gốc là thiếu `.gitattributes`, đã được xử lý bằng cách ép `LF` cho tệp dữ liệu và kết quả (xem mục 11.2).

### 9.3. Các ca đáng chú ý

| Ca | Mục đích | Mong đợi | Kết quả |
|---|---|---|---|
| Ba người, 1 phòng, bật ưu tiên | Heap lấy trước FIFO; không ngắt ca | Chờ 0/9/3 | Đạt |
| Ba người, 1 phòng, tắt ưu tiên | Mọi người vào FIFO | Chờ 0/4/8 | Đạt |
| Cấp cứu đến khi phòng bận | Không ngắt ca đang khám | Vào heap, chờ hết ca hiện tại | Đạt |
| Hai phòng cùng khoa hòa số chờ | Chọn mã phòng nhỏ nhất, cập nhật hàng trước người kế tiếp | Người đầu vào phòng 1, người sau vào phòng 2 | Đạt |
| Phút 479 và 480 | Biên giờ nhận | 479 chấp nhận; 480 từ chối | Đạt |
| Mã hoặc số thứ tự trùng | Kho không đổi khi lỗi | Báo lỗi | Đạt |
| Tuổi âm, khoa ngoài 1–3, thời lượng 0 | Kiểm tra miền | Báo lỗi, không thêm | Đạt |
| Kho rỗng, menu 7 | Không chia cho 0 | "Chua co du lieu" | Đạt |
| Tệp có dòng sai xen kẽ (`invalid_mix.txt`) | Cô lập dòng lỗi | Nhận 2, từ chối 6, báo đúng số dòng | Đạt |
| Tệp CRLF | Đọc đúng trên Windows | Đạt | Đạt |
| Nhập thêm người giữa phiên rồi chạy hết, chạy lại | Con trỏ `arrivalCursor_` không bỏ sót, không xếp hai lần | Đủ người, mỗi người một lần | Đạt |
| 100.000 phần tử vào `LinkedQueue` | FIFO ở quy mô lớn | Đúng thứ tự | Đạt |
| 10.000 bệnh nhân vào `ClinicRoom` đủ 3 mức | Thứ tự gọi ở cả hai chế độ | Đúng thứ tự | Đạt |
| 10.000 bản ghi: sinh lại, nạp–lưu–nạp | Tất định và không mất dữ liệu | Trùng từng byte, từng trường khớp, phân bố khớp | Đạt |
| Ngày 10.000 người × 4 cấu hình | Bất biến trọn ngày ở quy mô lớn | Đủ bất biến | Đạt |
| Sinh lại `comparison.txt` và nhật ký | Tối ưu không đổi kết quả | Trùng từng byte | Đạt |

Bảng đầy đủ từng ca nằm ở Phụ lục A.

---

## Phụ lục A. Bảng kiểm thử tổng hợp

### A.1. Kiểm thử đơn vị

| Bộ | Lệnh | Số nhóm | Nội dung | Kết quả |
|---|---|---:|---|---|
| `tests/test_a.cpp` | `make test-a` | 12 | `LinkedQueue`: rỗng, một phần tử, FIFO, `clear`, 100.000 nút. `ClinicRoom`: cấu hình, phân luồng ưu tiên/thường, không ngắt ca, `reset`, ví dụ 0/9/3 và 0/4/8, 10.000 bệnh nhân | 12 / 12 PASS |
| `tests/test_b.cpp` | `make test-b` | 4 | `PriorityHeap` (thứ tự ba khóa, tăng mảng, dùng lại); `Statistics` (theo mức, trung bình chung, chống chia cho 0); Merge Sort (thứ tự giảm dần, hòa theo số thứ tự, kho rỗng) | 4 / 4 PASS |
| `tests/test_c.cpp` | `make test-c` | 5 | `PatientStore` (thứ tự, duy nhất, tìm, cấp số, reset); `FileIO` (CRLF, cô lập dòng lỗi, tiêu đề sai, đường dẫn lỗi, vòng ghi–đọc); `DataGenerator` (seed tất định, thứ tự, số thứ tự, biên); dữ liệu dự án (mẫu 30 bản ghi, `invalid_mix`, ngày 180); **dữ liệu 10.000** | 5 / 5 PASS |
| `tests/test_leader.cpp` | `make test-leader` | 12 | Hợp lệ đầu vào, biên ưu tiên; 4 kịch bản ba người; cùng phút, hòa phòng, đa khoa; biên 479/480, tràn số thứ tự; tiếp nhận tay; chen tiếp nhận; ngày 180 × 4; giải thích "vượt"; ngày 10.000 × 4 | 12 / 12 PASS |
| `tests/test_leader.cpp` (cô lập) | `make test-leader-isolated` | 10 | Cùng nội dung với phụ thuộc giả | 10 / 10 PASS |

### A.2. Kịch bản console (25 ca)

| Nhóm | Ca | Số đạt |
|---|---|---:|
| A | `a_20min`, `a_busy`, `a_empty`, `a_no_preempt`, `a_no_priority` | 5 / 5 |
| B | `b_empty_avg`, `b_format_example_2`, `b_midrun_stats`, `b_modes_sample`, `b_no_emergency`, `b_rerun_reset` | 6 / 6 |
| C | `c_admit_retry`, `c_compare`, `c_first_run`, `c_invalid_mix`, `c_log`, `c_log_failure` | 6 / 6 |
| Leader | `leader_closing`, `leader_compare_three`, `leader_emergency_busy`, `leader_restore_after_compare`, `leader_room_tie`, `leader_sample_4configs`, `leader_three_no_priority`, `leader_three_priority` | 8 / 8 |
| **Tổng** | `sh tests/console/run_console_tests.sh` | **25 / 25** |

---

## 10. Thực nghiệm và đánh giá

### 10.1. Điều kiện đo

| Mục | Giá trị |
|---|---|
| Dữ liệu | `generatePatients`, seed 2026, giờ đóng 480, thời lượng 5–15 |
| Kích thước | N = 1.000; 2.000; 5.000; 10.000; 20.000 |
| Cấu hình | 1 và 2 phòng mỗi khoa × bật và tắt ưu tiên (4 cấu hình) |
| Lặp | 5 lần, lấy **trung vị** |
| Quy trình mỗi lần | Sinh → lưu → nạp lại **một** lần, rồi 4 cấu hình chạy trên cùng kho (chỉ `initialize` lại, không sinh lại) |
| Đo | `std::chrono::steady_clock`: sinh dữ liệu, mô phỏng, Merge Sort, nạp, lưu. **Tắt in từng phút và nhật ký** |
| Biên dịch | `-O2` |
| Máy 1 | macOS 26.5.2 arm64, Apple clang 16.0.0, commit `8cdfbd1` (`results/bench_macos.csv`) |
| Máy 2 | Windows 11, AMD Ryzen 7 7435HS, GCC 15.2.0 (MSYS2), commit `2b0b039` (`results/bench_windows.csv`) |

Mỗi CSV có 100 dòng dữ liệu (5 kích thước × 4 cấu hình × 5 lần) và phần đầu ghi máy, hệ điều hành, compiler, cờ, commit, ngày đo. Cách chạy lại: Phụ lục B.

**Hạn chế của phép đo.** Lúc đo trên macOS, máy chạy thêm một ứng dụng nặng ở nền nên số đo macOS nhiễu; số đo Windows sạch hơn. Phần nhận xét về bậc tăng dựa chủ yếu vào độ dốc log–log trên cả hai máy, và sự chênh lệch trước/sau tối ưu (hàng chục đến hàng trăm lần) lớn hơn nhiều so với độ nhiễu.

### 10.2. So sánh bốn kịch bản (chờ trong mô hình, 180 người)

Dữ liệu `patients_day.txt`: 180 người (mức 0: 20, mức 1: 87, mức 2: 73), cùng một danh sách cho cả bốn kịch bản. Số liệu từ `results/comparison.txt`:

| Kịch bản | Mức 0 TB / max | Mức 1 TB / max | Mức 2 TB / max | Chờ TB chung | Chờ lớn nhất của hệ thống | Phút kết thúc |
|---|---|---|---|---:|---:|---:|
| 1 phòng, bật ưu tiên | 5,5 / 13 | 18,49 / 50 | 168,16 / 408 | 77,75 | 41 | 723 |
| 1 phòng, tắt ưu tiên | 74,45 / 220 | 80,03 / 241 | 74,97 / 231 | 77,36 | 43 | 723 |
| 2 phòng, bật ưu tiên | 2,55 / 8 | 4,30 / 19 | 4,03 / 32 | 3,99 | 7 | 492 |
| 2 phòng, tắt ưu tiên | 2,55 / 8 | 5,03 / 22 | 3,34 / 16 | 4,07 | 7 | 492 |

![Chờ trung bình theo mức ưu tiên và kịch bản](../Giai%20Doan%205/img/b_cho_trung_binh.png)

**Nhận xét.**

- **Ưu tiên chuyển thời gian chờ giữa các mức chứ không làm hệ thống chờ ít đi.** Với 1 phòng/khoa, bật ưu tiên kéo chờ trung bình mức 0 từ 74,45 xuống 5,5 phút (giảm 92,6%) và mức 1 từ 80,03 xuống 18,49 phút, nhưng đẩy mức 2 từ 74,97 lên 168,16 phút (chờ lớn nhất 408 phút). Chờ trung bình chung gần như không đổi (77,75 so với 77,36) và phút kết thúc đều là 723. Điều này hợp lý: tổng công việc và số phòng không đổi, ưu tiên chỉ đổi thứ tự phục vụ.
- **Thêm phòng mới làm hệ thống chờ ít đi.** Từ 1 lên 2 phòng/khoa, chờ trung bình chung giảm 94,9% (77,75 → 3,99 phút ở chế độ bật ưu tiên), hàng chờ lớn nhất của hệ thống giảm từ 41–43 xuống 7 người, và ngày kết thúc sớm hơn từ phút 723 xuống 492 (chỉ trễ 12 phút sau giờ đóng 480). Khoa Ngoại có 70 người với tổng thời lượng 697 phút, vượt 480 phút nhận bệnh, nên là điểm nghẽn rõ nhất khi chỉ có một phòng.
- **Với 2 phòng/khoa, hai chế độ gần như trùng.** Hàng của mỗi phòng ngắn (tối đa 1–2 người) nên hiếm khi một phòng có cả người trong heap lẫn người trong FIFO; ở 180 người chỉ có 5 cặp "vượt" (mục 6.4). Chờ trung bình chung chỉ lệch 0,08 phút (3,99 so với 4,07).
- **Giả định của dữ liệu.** Bộ sinh chọn tuổi đều trong 0–120 và 10% là cấp cứu nên khoảng một nửa bệnh nhân thuộc mức 1. Đây là giả định của mô hình, không phải phân bố thực tế.

### 10.3. Bộ thử tải 10.000 người

Cùng bốn kịch bản trên `patients_large.txt` (giờ nhận vẫn 480 phút):

| Kịch bản | Mức 0 TB | Mức 1 TB | Mức 2 TB | Chờ TB chung | Phút kết thúc |
|---|---:|---:|---:|---:|---:|
| 1 phòng, bật ưu tiên | 1.438,9 | 11.452,8 | 26.450,8 | 16.400,6 | 34.045 |
| 1 phòng, tắt ưu tiên | 16.308,4 | 16.381,9 | 16.510,8 | 16.425,7 | 34.045 |
| 2 phòng, bật ưu tiên | 606,0 | 5.605,8 | 13.102,1 | 8.079,4 | 17.236 |
| 2 phòng, tắt ưu tiên | 8.034,2 | 8.070,0 | 8.133,6 | 8.091,6 | 17.117 |

Hệ thống quá tải nặng (nhận 10.000 người trong 480 phút nhưng khám mất hơn 34.000 phút với 1 phòng/khoa), nên đây là **bộ thử tải** để kiểm đúng và hiệu năng, không mô tả một phòng khám thực tế. Xu hướng vẫn như ở 180 người: ưu tiên kéo chờ mức 0 và 1 xuống mạnh, đẩy mức 2 lên, chờ trung bình chung gần như không đổi; gấp đôi số phòng giảm chờ trung bình chung và phút kết thúc đi gần một nửa. Với 2 phòng, hai chế độ lệch nhau về phút kết thúc (17.236 và 17.117) có thể do hai cách xếp hàng dẫn tới cách chia phòng khác nhau khi số chờ hòa (chưa phân tích sâu).

### 10.4. Thời gian chạy

Thời gian mô phỏng, trung vị 5 lần (ms), **Windows** (số đo sạch hơn):

| N | 1 phòng, ưu tiên | 1 phòng, không | 2 phòng, ưu tiên | 2 phòng, không | Merge Sort | Sinh dữ liệu |
|---:|---:|---:|---:|---:|---:|---:|
| 1.000 | 0,771 | 0,666 | 0,672 | 0,671 | 0,140 | 7,7 |
| 2.000 | 1,548 | 1,379 | 1,381 | 1,397 | 0,273 | 31,3 |
| 5.000 | 3,755 | 3,405 | 3,869 | 3,451 | 0,743 | 224,1 |
| 10.000 | 7,995 | 7,611 | 7,436 | 7,661 | 1,584 | 1.192,5 |
| 20.000 | 17,720 | 16,450 | 17,474 | 15,819 | 3,575 | 5.921,4 |

![Thời gian mô phỏng theo N](../Giai%20Doan%205/img/b_thoi_gian_mo_phong.png)

![Merge Sort so với N log N](../Giai%20Doan%205/img/b_merge_sort_nlogn.png)

**Độ dốc log–log** (giữa N = 1.000 và N = 20.000; độ dốc 1 là tuyến tính, 2 là bình phương):

| Đại lượng | Windows | macOS | Kết luận |
|---|---:|---:|---|
| Mô phỏng, 1 phòng, ưu tiên | 1,05 | 1,25 (nhiễu) | Θ(N) |
| Mô phỏng, 2 phòng, ưu tiên | 1,09 | 0,97 | Θ(N) |
| Merge Sort | 1,08 | 1,03 | N log N |
| Sinh dữ liệu | 2,22 | 1,99 | O(N²) |
| Nạp tệp | 1,85 | 1,98 | O(N²) |
| Lưu tệp | 0,80 | 0,85 | O(N) |

**Nhận xét.**

- **Mô phỏng là Θ(N)** và **hai phòng/khoa không đổi bậc**: ở N = 20.000 trên Windows, 17,474 ms (2 phòng) so với 17,720 ms (1 phòng). Điều này khớp phân tích ở mục 7.2: thời gian tỉ lệ với `T`, mà `T` tăng theo N ở cả hai cấu hình (67.950 phút với 1 phòng, 34.012 phút với 2 phòng ở N = 20.000), và mỗi phút chỉ làm việc theo số phòng R (cố định).
- **Merge Sort khớp N log N.** Từ N = 1.000 lên 20.000 (tăng 20 lần), thời gian tăng 25,5 lần (0,140 → 3,575 ms); N log N tăng 20 × log(20.000)/log(1.000) ≈ 28,7 lần theo lý thuyết, cùng bậc với số đo. Các bước nhảy giữa hai kích thước liên tiếp (1,9–2,7 lần khi N tăng 2–2,5 lần) cũng cho thấy phần log nhỏ.
- **Bật hay tắt ưu tiên gần như không đổi chi phí chạy.** Chênh lệch giữa hai chế độ nằm trong độ nhiễu (ví dụ 17,720 và 16,450 ms ở N = 20.000), vì heap chỉ cần O(log q) mỗi lần gọi mà q nhỏ.
- **Chỗ nghẽn thật là sinh và nạp dữ liệu.** Ở N = 20.000 trên Windows, sinh dữ liệu mất 5.921 ms, gấp khoảng 330 lần mô phỏng. Nguyên nhân là `PatientStore::add` duyệt danh sách liên kết O(N) cho mỗi bản ghi (kiểm tra trùng mã, trùng số thứ tự, tìm chỗ chèn). Đây là cái giá của lựa chọn danh sách liên kết (mục 5.4): đổi lấy địa chỉ `Patient` ổn định. Với bộ 10.000 người thì mất khoảng 0,9–1,2 giây, chấp nhận được; nếu cần mở rộng nhiều hơn thì cần chỉ mục băm hoặc chèn có con trỏ cuối, và phải thống nhất lại header chung.
- **Vì sao toàn chương trình không phải O(log n):** xem mục 7.2.

### 10.5. Trước và sau tối ưu (macOS)

Thời gian mô phỏng, trung vị, bật ưu tiên (ms). Bản trước là commit `08345d0`, bản sau là `8cdfbd1`:

| N | 1 phòng: trước | 1 phòng: sau | 2 phòng: trước | 2 phòng: sau |
|---:|---:|---:|---:|---:|
| 1.000 | 4,665 | 0,433 | 2,434 | 1,020 |
| 2.000 | 40,631 | 2,007 | 20,108 | 1,706 |
| 5.000 | 208,868 | 5,204 | 104,005 | 3,625 |
| 10.000 | 790,456 | 7,505 | 397,363 | 8,249 |
| 20.000 | 2.975,445 | 18,555 | 1.498,203 | 18,631 |

![Trước và sau tối ưu](img/g6_truoc_sau_toi_uu.png)

Trước tối ưu, độ dốc log–log là 2,16 (1 phòng) và 2,14 (2 phòng): gấp đôi N thì thời gian tăng khoảng 4 lần. Sau tối ưu là 1,25 và 0,97. Ở N = 20.000, bản sau nhanh hơn khoảng 160 lần (1 phòng) và 80 lần (2 phòng). Lịch khám không đổi: mã băm (phút bắt đầu, mã phòng) của từng bệnh nhân giống hệt ở 20 điểm đo, và `results/comparison.txt` cùng nhật ký sinh lại trùng từng byte (mục 7.3).

![Các thành phần thời gian theo N](img/g6_thanh_phan_thoi_gian.png)

Biểu đồ trên đặt các thành phần cạnh nhau: sau tối ưu, mô phỏng và Merge Sort nằm xa dưới đường sinh dữ liệu và nạp tệp ở mọi N, và khoảng cách tăng theo N.

![macOS và Windows](img/g6_macos_windows.png)

### 10.6. Bộ nhớ

**Lý thuyết** (Windows 64 bit, MinGW-w64; số `sizeof` do thành viên A đo): `Patient` 104 byte; nút của kho 112 byte; nút FIFO 16 byte; mỗi ô heap 8 byte. Một kho cộng một người chờ trong hàng: `N × (112 + 16) = 128 N` byte. Chương trình đo giữ hai kho (sinh và nạp lại): `N × (2 × 112 + 16) = 240 N` byte.

**Thực tế macOS** (`/usr/bin/time -l ./build/bench --sizes N --reps 1`, `results/memory_macos.txt`):

| N | RSS đỉnh (byte) | Peak footprint (byte) | Lý thuyết 240 N (byte) |
|---:|---:|---:|---:|
| 1.000 | 2.146.304 | 1.687.912 | 240.000 |
| 2.000 | 2.523.136 | 2.064.744 | 480.000 |
| 5.000 | 3.670.016 | 3.211.624 | 1.200.000 |
| 10.000 | 5.586.944 | 5.095.784 | 2.400.000 |
| 20.000 | 7.766.016 | 7.684.456 | 4.800.000 |

Từ N = 10.000 lên 20.000, peak footprint tăng 2.588.672 byte, tức khoảng **259 byte mỗi bệnh nhân**, sát 240 byte của lý thuyết (chênh khoảng 8%, do tiêu đề cấp phát của allocator và bộ đệm đọc/ghi). Phần cố định khoảng 1,4 MB là bộ nhớ của tiến trình. Trên Windows, A đo đỉnh 8.765.440 byte ở N = 10.000 và 11.984.896 byte ở N = 20.000, cũng tăng tuyến tính (khoảng 322–337 byte mỗi bệnh nhân). Cả hai máy xác nhận **bộ nhớ O(N)**.

Nhờ hàng đợi và heap chỉ giữ con trỏ `Patient*` (8 byte) thay vì sao chép `Patient` (104 byte), chi phí hàng đợi của 20.000 người không quá khoảng 320 KB và không tăng khi chạy nhiều kịch bản liên tiếp.

**Trên Linux** (Ubuntu 24.04 arm64, `-O2`), chạy menu 9 (4 kịch bản) trên 10.000 bản ghi: RSS đỉnh 4.980 KB, thời gian 1,04 giây cho cả nạp, bốn mô phỏng và ghi kết quả.

### 10.7. Rò rỉ và lỗi bộ nhớ

| Công cụ | Điều kiện | Kết quả |
|---|---|---|
| `leaks --atExit` (macOS) | Menu 9, `patients_day.txt` | 0 rò rỉ |
| UBSan (macOS) | Menu 9, `patients_day.txt` | Không lỗi |
| AddressSanitizer (Linux) | `make test-asan` (test Leader và bộ mẫu 4 cấu hình) | Không lỗi |
| AddressSanitizer + UBSan (Linux, có LeakSanitizer) | Menu 9 trên `patients_large.txt` (10.000 bản ghi) | Nạp 10.000/0 từ chối; thoát mã 0; không dòng `ERROR`, `runtime error` hay `LeakSanitizer`; kết quả trùng bản `-O2` |

ASan của Apple clang trên máy macOS của nhóm dừng ngay lúc khởi động (lỗi toolchain, chưa chạy tới mã của nhóm), nên ASan được chạy trên Linux. Kết quả Linux là kết quả ASan chính thức của nhóm.

---

## 11. Kết luận

### 11.1. Đã đạt

- Cài đặt thủ công đủ cấu trúc dữ liệu theo yêu cầu: FIFO bằng danh sách liên kết, min-heap trên mảng động, kho bệnh nhân bằng danh sách liên kết có thứ tự, Merge Sort ổn định; không dùng container STL hay `sort`/`find` trong phần lõi.
- Mô phỏng theo phút đúng quy tắc (ưu tiên, không ngắt ca, chọn phòng theo số chờ), có nhật ký từng phút, thống kê theo mức và so sánh bốn kịch bản trên cùng dữ liệu. Ví dụ tính tay được kiểm bằng test tự động.
- Kiểm thử bốn lớp (33 nhóm đơn vị, 25 kịch bản console, bất biến trọn ngày 180 và 10.000 người), ASan/UBSan không lỗi trên Linux, không rò rỉ bộ nhớ.
- Đo hiệu năng trên hai máy; phát hiện và sửa chỗ nghẽn Θ(N²) của mô phỏng (nhanh hơn khoảng 160 lần ở N = 20.000, lịch khám không đổi); xác nhận bậc tăng của từng thành phần bằng độ dốc log–log.

### 11.2. Bài học

- **Đo trước khi tối ưu.** Số đo giai đoạn 4 cho thấy mô phỏng tăng gấp bốn khi gấp đôi N, chỉ ra đúng hai chỗ duyệt lại cả kho mỗi phút. Sửa hai chỗ đó đủ để về Θ(N).
- **Một kết quả đúng phải trùng từng byte.** Việc so `comparison.txt` và nhật ký trước và sau tối ưu bằng so sánh từng byte, cùng đột biến thử, cho độ tin cậy cao hơn nhiều so với chỉ đọc mã.
- **Dữ liệu tệp cũng là mã.** Hai lỗi nằm ngoài mã C++: tệp `data/patients_large.txt` từng rỗng (0 byte) dù tài liệu ghi là đã có, và `test-c` trên Windows lệch vì Git đổi dấu xuống dòng. Cả hai được xử lý bằng test so sánh tệp và `.gitattributes`.
- **Hiệu năng toàn chương trình do phần chậm nhất quyết định.** Heap và mô phỏng nhanh, nhưng nạp dữ liệu O(N²) mới là phần chiếm thời gian khi N lớn.

### 11.3. Hạn chế

- Sinh và nạp dữ liệu O(N²) trong `PatientStore::add`.
- Chưa làm bỏ về và aging (không có trong yêu cầu bắt buộc).
- `arrivalCursor_` giả định kho không bị xóa hay nạp lại giữa phiên; hiện được `ConsoleUI` bảo đảm bằng cách từ chối menu 1 và 2 sau khi khởi tạo.
- Số đo macOS bị nhiễu; ASan chạy trên Linux (Docker) chứ không phải WSL; kết quả Windows sau `.gitattributes` và sau test 10.000 chưa được chạy lại.
- Bộ 10.000 người quá tải so với giờ nhận 480 phút nên chỉ phù hợp để thử tải, không phản ánh phòng khám thực tế.

### 11.4. Hướng phát triển

- Thay `findById` và `containsTicket` bằng bảng băm tự cài (hoặc chèn có con trỏ cuối khi dữ liệu đã sắp) để đưa nạp dữ liệu về O(N) hoặc O(N log N); cần thống nhất lại header chung.
- Thêm bỏ về và aging, và so sánh dưới các phân bố tuổi thực tế hơn.
- Mô phỏng theo sự kiện thay cho theo phút nếu thời lượng khám lớn.

---

## 12. Tài liệu tham khảo

1. T. H. Cormen, C. E. Leiserson, R. L. Rivest, C. Stein. *Introduction to Algorithms*, 4th ed. MIT Press, 2022. (Hàng đợi, heap và hàng ưu tiên, Merge Sort, phân tích khấu hao.)
2. D. E. Knuth. *The Art of Computer Programming, Vol. 1: Fundamental Algorithms*, 3rd ed. Addison-Wesley, 1997. (Danh sách liên kết, hàng đợi.)
3. J. W. J. Williams. "Algorithm 232: Heapsort." *Communications of the ACM* 7(6), 347–348, 1964.
4. R. W. Floyd. "Algorithm 245: Treesort 3." *Communications of the ACM* 7(12), 701, 1964.
5. D. E. Knuth. *The Art of Computer Programming, Vol. 3: Sorting and Searching*, 2nd ed. Addison-Wesley, 1998. (Merge Sort và tính ổn định.)
6. ISO/IEC 14882:2017. *Programming Language C++* (C++17).
7. Tài liệu nội bộ của nhóm: `README.md`, `01_Tong_quan_6_giai_doan.md`, và các tệp thiết kế, bàn giao trong `docs/Giai Doan 1` đến `docs/Giai Doan 6`.

`[Nhóm bổ sung bài báo gốc hoặc tài liệu giảng viên gợi ý nếu thuộc nhóm yêu cầu chương Cơ sở lý thuyết riêng, và mọi nguồn đã tham khảo thêm.]`

---

## Phụ lục B. Hướng dẫn chạy lại các số đo

```bash
git clone <địa chỉ kho> Lab && cd Lab        # nhánh main
make                                          # Windows: mingw32-make
make test-all && make test-console            # kiểm thử
make test-asan                                # Linux: AddressSanitizer
make bench MACHINE=macos                      # ghi results/bench_macos.csv (Windows: mingw32-make bench MACHINE=windows)
make bench-quick                              # thử nhanh 2 kích thước × 2 lần
/usr/bin/time -l ./build/bench --sizes 20000 --reps 1 --out build/mem.csv   # macOS; Linux: /usr/bin/time -v
./build/clinic_simulator                      # chương trình console
```

Dữ liệu 10.000 bản ghi: menu 2 với `10000`, `480`, `5`, `15`, seed `2026`, rồi menu 8 → 1 để lưu; kết quả phải trùng từng byte với `data/patients_large.txt` (SHA-256 `8f95a0ae…d8ec`). Các biểu đồ `g6_*.png` được vẽ bằng Python/matplotlib từ ba tệp CSV trong `results/`.
