# Bài 03: Kiểu Dữ Liệu Cơ Bản

> **Trạng thái:** 🔄 Đang học (đã xong String, List — còn Set, Hash, Sorted Set)

---

## 1. String — Kiểu dữ liệu nền tảng

**String** là kiểu dữ liệu cơ bản nhất, mỗi key chứa một giá trị duy nhất. Giá trị có thể là:
- Chuỗi văn bản: `"hello"`
- Số nguyên: `42`
- Binary data: ảnh, file (tối đa **512MB**)

### Các command cốt lõi

```redis
-- Gán và lấy giá trị
SET name "Redis Learner"
GET name                        → "Redis Learner"

-- Gán nhiều key cùng lúc
MSET city "Hanoi" country "Vietnam"
MGET city country               → "Hanoi", "Vietnam"

-- Gán kèm thời gian sống (TTL)
SET token "abc123" EX 60        -- Tự xóa sau 60 giây
TTL token                       -- Xem còn bao nhiêu giây

-- Tăng/giảm số (atomic — an toàn khi nhiều client cùng gọi)
SET counter 10
INCR counter                    → 11
INCRBY counter 5                → 16
DECR counter                    → 15

-- Chỉ SET nếu key chưa tồn tại (dùng cho distributed lock)
SETNX lock "process-1"          → 1 (thành công)
SETNX lock "process-2"          → 0 (thất bại, key đã có)
```

### Ứng dụng thực tế của String
- **Cache**: `SET user:1:profile "{json data}" EX 300`
- **Counter**: Đếm lượt xem, like (`INCR article:1:views`)
- **Rate limiting**: Đếm số request (`INCR rate:user:1` + `EXPIRE`)
- **Distributed lock**: Dùng `SETNX` + `EX` để khóa tài nguyên

---

## 2. List — Danh sách có thứ tự

**List** trong Redis giống như một **linked list** — danh sách các phần tử có thứ tự, có thể thêm/lấy từ **cả hai đầu** (trái và phải).

### Các command cốt lõi

```redis
-- Thêm phần tử vào đầu danh sách (bên trái)
LPUSH tasks "task1"
LPUSH tasks "task2" "task3"

-- Thêm phần tử vào cuối danh sách (bên phải)
RPUSH tasks "task4"

-- Xem toàn bộ danh sách (0 = đầu, -1 = cuối)
LRANGE tasks 0 -1
→ "task3", "task2", "task1", "task4"

-- Lấy và XÓA phần tử từ đầu (trái)
LPOP tasks              → "task3"

-- Lấy và XÓA phần tử từ cuối (phải)
RPOP tasks              → "task4"

-- Xem độ dài danh sách
LLEN tasks              → 2

-- Xem phần tử theo index (không xóa)
LINDEX tasks 0          → "task2"
```

### Ứng dụng thực tế

**1. Message Queue đơn giản** (hàng đợi xử lý):
```redis
-- Producer đẩy job vào
LPUSH queue:email "send to user:1"
LPUSH queue:email "send to user:2"

-- Consumer lấy job ra xử lý (FIFO: vào trước ra trước)
RPOP queue:email        → "send to user:1"
```

**2. Lưu N hoạt động gần nhất** (recent activity):
```redis
-- Mỗi khi user xem sản phẩm
LPUSH user:1:recent "product:50"
LPUSH user:1:recent "product:23"
LPUSH user:1:recent "product:99"

-- Chỉ giữ 10 sản phẩm gần nhất
LTRIM user:1:recent 0 9

-- Lấy ra hiển thị
LRANGE user:1:recent 0 -1
```

---

## 3. Set _(chưa học)_

## 4. Hash _(chưa học)_

## 5. Sorted Set _(chưa học)_

---

## Câu hỏi phát sinh

### Q1: Các thao tác atomic như INCR, SETNX — "an toàn khi nhiều client cùng gọi" nghĩa là gì?

#### Vấn đề khi KHÔNG có atomic

Giả sử bạn có một counter đếm lượt like, hiện tại `likes = 10`. Hai người dùng bấm like **cùng lúc**.

**Nếu dùng cách thông thường** (đọc → xử lý → ghi):

```
Client A: GET likes          → 10
Client B: GET likes          → 10      ← cả hai đọc được 10
Client A: SET likes 11       → 11
Client B: SET likes 11       → 11      ← GHI ĐÈ! Mất 1 like
```

Kết quả: `likes = 11`, nhưng đáng lẽ phải là `12`. Đây gọi là **race condition**.

#### Atomic giải quyết như thế nào?

Redis là **single-threaded**, mỗi command được xử lý **tuần tự**, không bao giờ có 2 command chạy xen kẽ nhau.

Khi dùng `INCR`:

```
Client A: INCR likes         → 11      ← Redis xử lý xong A
Client B: INCR likes         → 12      ← rồi mới xử lý B
```

Kết quả: `likes = 12` — **chính xác**!

`INCR` là **một command duy nhất** thực hiện cả "đọc + tăng + ghi" trong một bước, không có kẽ hở để client khác chen vào giữa. Đó chính là **atomic** (nguyên tử — không thể chia nhỏ).

#### Tương tự với distributed lock (SETNX)

Hai server cùng muốn xử lý một đơn hàng:

```
Server A: SETNX order:99:lock "A"    → 1 (thành công, lấy được lock)
Server B: SETNX order:99:lock "B"    → 0 (thất bại, key đã tồn tại)
```

Vì `SETNX` là atomic, **chỉ đúng 1 server** giành được lock, không bao giờ xảy ra trường hợp cả hai cùng thành công.

> **Tóm lại:** Atomic = command thực thi trọn vẹn trong một bước, không bị client khác chen giữa. Nhờ single-threaded nên Redis đảm bảo điều này một cách tự nhiên, không cần mutex hay lock như database truyền thống.

---

### Q2: Tại sao single-threaded rồi mà vẫn có 2 lệnh được gọi cùng lúc?

Cần phân biệt 2 thứ: **ai gửi command** và **ai xử lý command**.

#### Gửi vs Xử lý — hai chuyện khác nhau

```
┌──────────┐    ┌──────────┐
│ Client A │    │ Client B │   ← Nhiều client gửi ĐỒNG THỜI qua network
└────┬─────┘    └────┬─────┘
     │               │
     ▼               ▼
┌────────────────────────────┐
│        Hàng đợi (Queue)    │   ← Redis nhận về, xếp vào hàng đợi
│  [INCR likes] [INCR likes] │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│   Redis Engine (1 thread)  │   ← Xử lý TỪNG command một, tuần tự
│   1. INCR likes → 11      │
│   2. INCR likes → 12      │
└────────────────────────────┘
```

- **Client** có hàng nghìn cái, chạy trên nhiều server khác nhau, gửi command **cùng lúc** qua network → đây là chuyện bình thường
- **Redis** nhận tất cả command về, xếp vào **queue**, rồi xử lý **từng cái một** trên 1 thread

Đúng rồi — tại một thời điểm Redis chỉ xử lý 1 command. Đó chính là lý do nó **an toàn**.

#### Vậy vấn đề nằm ở đâu?

Vấn đề xảy ra khi dùng **2 command riêng lẻ** thay vì 1 command atomic:

```
Client A: GET likes       ← Redis xử lý, trả về 10
Client B: GET likes       ← Redis xử lý, trả về 10
Client A: SET likes 11    ← Redis xử lý, ghi 11
Client B: SET likes 11    ← Redis xử lý, ghi 11  ← SAI!
```

Mỗi command đều được xử lý tuần tự, không vấn đề gì. Nhưng **giữa GET và SET** của Client A, Redis đã kịp xử lý GET của Client B. Logic "đọc rồi ghi" bị **xen kẽ** giữa 2 client.

Còn `INCR` gộp cả "đọc + tăng + ghi" thành **1 command duy nhất**, nên không có kẽ hở để xen vào.

> **Tóm lại:** Single-threaded đảm bảo mỗi command là atomic. Nhưng nếu logic của bạn cần **nhiều command liên tiếp** mà không bị xen kẽ, thì phải dùng `INCR`, `SETNX`, hoặc **Transaction/Lua Script** (sẽ học ở bài 07).

---

**Bài trước:** [Bài 02 - Cài đặt và cấu hình Redis](../02-cai-dat-va-cau-hinh/bai-hoc.md)
**Bài tiếp theo:** [Bài 04 - Kiểu dữ liệu nâng cao](../04-kieu-du-lieu-nang-cao/bai-hoc.md)
