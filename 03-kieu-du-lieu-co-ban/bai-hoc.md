# Bài 03: Kiểu Dữ Liệu Cơ Bản

> **Trạng thái:** Hoàn thành

---

## Quy tắc đặt tên command trong Redis

Command thường bắt đầu bằng chữ cái đại diện cho **kiểu dữ liệu**:

| Prefix | Kiểu dữ liệu |
|--------|--------------|
| _(không có)_ | String |
| **L** / **R** | List (Left/Right cho hướng, List cho thao tác chung) |
| **S** | Set |
| **H** | Hash |
| **Z** | Sorted Set |

Phần sau là hành động: **ADD**, **GET**, **SET**, **REM** (Remove), **POP**, **PUSH**, **RANGE**, **CARD** (Cardinality), **MEMBERS**, **SCORE**, **RANK**...

---

## 1. String — Kiểu dữ liệu nền tảng

**String** là kiểu dữ liệu cơ bản nhất, mỗi key chứa một giá trị duy nhất. Giá trị có thể là:
- Chuỗi văn bản: `"hello"`
- Số nguyên: `42`
- Binary data: ảnh, file (tối đa **512MB**)

Bản chất tất cả value trong Redis đều là **binary-safe string** (chuỗi bytes). Khi bạn lưu số `42`, Redis lưu chuỗi `"42"`. Command như `INCR` sẽ parse string → integer → tăng → chuyển lại string.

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

### Ứng dụng thực tế
- **Cache**: `SET user:1:profile "{json data}" EX 300`
- **Counter**: Đếm lượt xem, like (`INCR article:1:views`)
- **Rate limiting**: Đếm số request (`INCR rate:user:1` + `EXPIRE`)
- **Distributed lock**: Dùng `SETNX` + `EX` để khóa tài nguyên

---

## 2. List — Danh sách có thứ tự

**List** trong Redis hoạt động giống **linked list** — danh sách các phần tử có thứ tự, có thể thêm/lấy từ **cả hai đầu** (trái và phải).

```
        LPUSH →  ┌───┬───┬───┬───┐  ← RPUSH
                 │ C │ B │ A │ D │
        LPOP  →  └───┴───┴───┴───┘  ← RPOP
        (trái)                        (phải)
```

### Quy tắc đặt tên command của List

| Prefix | Nghĩa | Gốc từ |
|--------|--------|--------|
| **L** | Bên trái (đầu danh sách) HOẶC tên kiểu List | **L**eft / **L**ist |
| **R** | Bên phải (cuối danh sách) | **R**ight |

| Suffix | Nghĩa | Gốc từ |
|--------|--------|--------|
| **PUSH** | Đẩy phần tử vào | Push |
| **POP** | Lấy phần tử ra (và xóa) | Pop |
| **RANGE** | Xem một khoảng phần tử | Range |
| **LEN** | Đếm độ dài | Length |
| **INDEX** | Xem theo vị trí | Index |
| **TRIM** | Cắt bỏ phần tử ngoài khoảng | Trim |

`LRANGE`, `LLEN`, `LINDEX`, `LTRIM` — chữ **L** là **List** (tên kiểu dữ liệu), không phải Left.

### Các command cốt lõi

```redis
-- Thêm phần tử vào ĐẦU danh sách (bên trái)
LPUSH tasks "task1"
LPUSH tasks "task2" "task3"
-- Kết quả: ["task3", "task2", "task1"]
-- (task3 được push cuối cùng nên nằm đầu)

-- Thêm phần tử vào CUỐI danh sách (bên phải)
RPUSH tasks "task4"
-- Kết quả: ["task3", "task2", "task1", "task4"]

-- Xem toàn bộ danh sách (0 = đầu, -1 = cuối)
LRANGE tasks 0 -1
→ "task3", "task2", "task1", "task4"

-- Xem 2 phần tử đầu tiên
LRANGE tasks 0 1
→ "task3", "task2"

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

**1. Message Queue đơn giản** — hàng đợi xử lý kiểu FIFO (vào trước ra trước):
```redis
-- Producer đẩy job vào bên trái
LPUSH queue:email "send to user:1"
LPUSH queue:email "send to user:2"

-- Consumer lấy job ra từ bên phải (cái vào trước sẽ ra trước)
RPOP queue:email        → "send to user:1"
RPOP queue:email        → "send to user:2"
```

**2. Lưu N hoạt động gần nhất** — ví dụ "sản phẩm đã xem gần đây":
```redis
-- Mỗi khi user xem sản phẩm → push vào đầu
LPUSH user:1:recent "product:50"
LPUSH user:1:recent "product:23"
LPUSH user:1:recent "product:99"

-- Chỉ giữ lại 10 sản phẩm gần nhất, cắt bỏ phần còn lại
LTRIM user:1:recent 0 9

-- Lấy ra hiển thị
LRANGE user:1:recent 0 -1
→ "product:99", "product:23", "product:50"
```

---

## 3. Set — Tập hợp không trùng lặp

**Set** giống khái niệm tập hợp trong toán học:
- Mỗi phần tử chỉ xuất hiện **đúng 1 lần** (tự động loại trùng)
- **Không có thứ tự** (không có index như List)

### Cách Set phân biệt trùng lặp

Bằng **so sánh chính xác chuỗi bytes** (byte-by-byte comparison):

```redis
SADD myset "42"
SADD myset "42"        → 0 (trùng, không thêm)

SADD myset "42"
SADD myset " 42"       → 1 (khác! có dấu cách phía trước)

SADD myset "Hello"
SADD myset "hello"     → 1 (khác! phân biệt hoa/thường)
```

Redis không hiểu ngữ nghĩa — chỉ so sánh từng byte.

### Các command cốt lõi

```redis
-- Thêm phần tử vào set
SADD tags "redis" "database" "nosql"

-- Thêm phần tử đã tồn tại → bị bỏ qua
SADD tags "redis"              → 0 (không thêm, đã có rồi)

-- Xem tất cả phần tử
SMEMBERS tags                  → "redis", "database", "nosql"

-- Kiểm tra phần tử có tồn tại không
SISMEMBER tags "redis"         → 1 (có)
SISMEMBER tags "mysql"         → 0 (không)

-- Đếm số phần tử
SCARD tags                     → 3

-- Xóa phần tử
SREM tags "nosql"
```

| Command | Gốc | Nghĩa |
|---------|------|--------|
| **SADD** | Set + Add | Thêm vào set |
| **SMEMBERS** | Set + Members | Xem các thành viên |
| **SISMEMBER** | Set + Is Member | Kiểm tra có phải thành viên không |
| **SCARD** | Set + Cardinality | Đếm số lượng |
| **SREM** | Set + Remove | Xóa phần tử |

### Phép toán tập hợp — điểm mạnh đặc biệt

```redis
SADD user:1:friends "A" "B" "C"
SADD user:2:friends "B" "C" "D"

-- GIAO: phần tử chung giữa 2 set → bạn chung
SINTER user:1:friends user:2:friends      → "B", "C"

-- HỢP: tất cả phần tử gộp lại
SUNION user:1:friends user:2:friends      → "A", "B", "C", "D"

-- HIỆU: có trong set 1 nhưng KHÔNG có trong set 2
SDIFF user:1:friends user:2:friends       → "A"
```

| Command | Gốc | Phép toán |
|---------|------|-----------|
| **SINTER** | Set + Intersection | Giao |
| **SUNION** | Set + Union | Hợp |
| **SDIFF** | Set + Difference | Hiệu |

**Lưu ý:** `SDIFF` không đối xứng — thứ tự key quan trọng:
```redis
SDIFF user:1:friends user:2:friends    → "A"   (trong 1 mà không trong 2)
SDIFF user:2:friends user:1:friends    → "D"   (trong 2 mà không trong 1)
```

### Quy ước đặt tên key với dấu `:`

`user:1:friends` chỉ là **tên key** bình thường. Dấu `:` là quy ước phổ biến để tạo namespace:

```
user:1:friends    →  user / 1 / friends
                     (loại) (id) (thuộc tính)
```

Redis không hiểu dấu `:` là gì — đây chỉ là best practice vì dễ đọc, dễ tìm (`KEYS user:1:*`), và RedisInsight tự nhóm theo dấu `:` để hiển thị dạng cây.

### So sánh với SQL

Với bài toán phép toán tập hợp đơn thuần, Redis gọn và nhanh hơn:

```sql
-- SQL: Tìm bạn chung (cần JOIN)
SELECT f1.friend_id
FROM friendships f1
INNER JOIN friendships f2 ON f1.friend_id = f2.friend_id
WHERE f1.user_id = 1 AND f2.user_id = 2;
```

```redis
-- Redis: 1 command
SINTER user:1:friends user:2:friends
```

Tuy nhiên SQL mạnh hơn khi cần query có điều kiện phức tạp, transaction ACID đầy đủ, và dùng disk rẻ hơn RAM. Mỗi công cụ có thế mạnh riêng.

### Ứng dụng thực tế
- **Danh sách unique**: IP đã truy cập, user đã like bài viết
- **Tag system**: Mỗi bài viết là 1 set tags, tìm bài có chung tag bằng `SINTER`
- **Bạn chung / gợi ý kết bạn**: `SINTER` tìm bạn chung, `SDIFF` gợi ý người chưa kết bạn

---

## 4. Hash — Lưu trữ object

**Hash** giống một **object/dictionary** — lưu nhiều cặp **field-value** trong cùng một key. Rất phù hợp để biểu diễn một đối tượng.

```
// JavaScript object
const user = { name: "Cuong", age: "25", city: "Hanoi" }

// Redis Hash — tương đương
HSET user:1 name "Cuong" age "25" city "Hanoi"
```

### Các command cốt lõi

```redis
-- Gán field-value (1 hoặc nhiều field cùng lúc)
HSET user:1 name "Cuong" age "25" city "Hanoi"

-- Lấy 1 field
HGET user:1 name              → "Cuong"

-- Lấy nhiều field
HMGET user:1 name city        → "Cuong", "Hanoi"

-- Lấy TẤT CẢ field-value
HGETALL user:1
→ "name"  "Cuong"
  "age"   "25"
  "city"  "Hanoi"

-- Kiểm tra field có tồn tại không
HEXISTS user:1 email          → 0 (không có)

-- Xóa field
HDEL user:1 city

-- Đếm số field
HLEN user:1                   → 2 (còn name, age)

-- Lấy danh sách tất cả field names
HKEYS user:1                  → "name", "age"

-- Lấy danh sách tất cả values
HVALS user:1                  → "Cuong", "25"

-- Tăng giá trị số (atomic)
HINCRBY user:1 age 1          → 26
```

| Command | Gốc | Nghĩa |
|---------|------|--------|
| **HSET** | Hash + Set | Gán field-value |
| **HGET** | Hash + Get | Lấy value của 1 field |
| **HMGET** | Hash + Multiple Get | Lấy value của nhiều field |
| **HGETALL** | Hash + Get All | Lấy tất cả |
| **HEXISTS** | Hash + Exists | Kiểm tra field tồn tại |
| **HDEL** | Hash + Delete | Xóa field |
| **HLEN** | Hash + Length | Đếm số field |
| **HINCRBY** | Hash + Increment By | Tăng giá trị số |

### Tại sao dùng Hash thay vì String JSON?

| | String (JSON) | Hash |
|--|---------------|------|
| Lấy 1 field | GET cả JSON → parse → lấy field | `HGET user:1 name` — lấy đúng field cần |
| Cập nhật 1 field | GET → parse → sửa → stringify → SET lại | `HSET user:1 age 26` — sửa trực tiếp |
| Tăng số | GET → parse → tăng → SET (không atomic!) | `HINCRBY user:1 age 1` — atomic |
| Bộ nhớ | Lớn hơn khi object nhỏ | Redis tối ưu bộ nhớ cho hash nhỏ |

> **Quy tắc:** Nếu thường xuyên đọc/ghi **từng field riêng lẻ** → Hash. Nếu luôn đọc/ghi **cả object** cùng lúc → String JSON cũng ổn.

### Ứng dụng thực tế
- **User profile**: `HSET user:1 name "Cuong" email "cuong@mail.com" role "dev"`
- **Product info**: `HSET product:50 title "Laptop" price "15000000" stock "20"`
- **Session storage**: `HSET session:abc123 user_id "1" login_at "2026-03-22" ip "1.2.3.4"`

---

## 5. Sorted Set — Tập hợp có sắp xếp

**Sorted Set** (hay **ZSet**) giống Set — **không trùng lặp** — nhưng mỗi phần tử gắn thêm một **score** (điểm số). Redis tự động **sắp xếp theo score từ thấp đến cao**.

```
Sorted Set "leaderboard"

Score   Member
─────   ──────
100     "Alice"
250     "Bob"
480     "Cuong"
```

Prefix **Z** = Sorted Set (dùng Z vì chữ S đã dành cho Set).

### Các command cốt lõi

```redis
-- Thêm phần tử với score
ZADD leaderboard 100 "Alice"
ZADD leaderboard 480 "Cuong"
ZADD leaderboard 250 "Bob"

-- Xem theo thứ tự score TĂNG DẦN (kèm score)
ZRANGE leaderboard 0 -1 WITHSCORES
→ "Alice" 100, "Bob" 250, "Cuong" 480

-- Xem theo thứ tự GIẢM DẦN (top cao nhất trước)
ZREVRANGE leaderboard 0 -1 WITHSCORES
→ "Cuong" 480, "Bob" 250, "Alice" 100

-- Xem top 2 cao nhất
ZREVRANGE leaderboard 0 1 WITHSCORES
→ "Cuong" 480, "Bob" 250

-- Xem score của 1 member
ZSCORE leaderboard "Bob"        → 250

-- Xem thứ hạng (rank), bắt đầu từ 0
ZRANK leaderboard "Alice"       → 0 (thấp nhất)
ZREVRANK leaderboard "Cuong"    → 0 (cao nhất)

-- Tăng score (atomic)
ZINCRBY leaderboard 200 "Alice"  → 300
-- Alice giờ: 300, tự động sắp lại: Bob(250) < Alice(300) < Cuong(480)

-- Đếm số phần tử
ZCARD leaderboard               → 3

-- Lấy phần tử có score trong khoảng
ZRANGEBYSCORE leaderboard 200 400
→ "Bob", "Alice"

-- Xóa phần tử
ZREM leaderboard "Bob"
```

| Command | Gốc | Nghĩa |
|---------|------|--------|
| **ZADD** | Z + Add | Thêm phần tử kèm score |
| **ZRANGE** | Z + Range | Lấy theo khoảng (score tăng dần) |
| **ZREVRANGE** | Z + Reverse Range | Lấy theo khoảng (score giảm dần) |
| **ZSCORE** | Z + Score | Xem score |
| **ZRANK** | Z + Rank | Xem thứ hạng (thấp → cao) |
| **ZREVRANK** | Z + Reverse Rank | Xem thứ hạng (cao → thấp) |
| **ZINCRBY** | Z + Increment By | Tăng score |
| **ZCARD** | Z + Cardinality | Đếm số phần tử |
| **ZRANGEBYSCORE** | Z + Range By Score | Lấy theo khoảng score |
| **ZREM** | Z + Remove | Xóa phần tử |

### Ứng dụng thực tế
- **Leaderboard**: Score = điểm số, member = user ID → top player ngay lập tức
- **Trending posts**: Score = lượt tương tác, member = post ID → bài hot nhất
- **Job scheduling**: Score = timestamp, member = job ID → lấy job cần chạy bằng `ZRANGEBYSCORE`
- **Rate limiting nâng cao**: Score = thời gian request, đếm request trong sliding window

---

## Tóm tắt 5 kiểu dữ liệu

| Kiểu | Đặc điểm | Ứng dụng chính |
|------|----------|----------------|
| **String** | 1 key = 1 value | Cache, counter, lock |
| **List** | Có thứ tự, cho phép trùng | Queue, recent activity |
| **Set** | Không trùng, không thứ tự | Unique list, phép toán tập hợp |
| **Hash** | Nhiều field-value trong 1 key | Object/profile storage |
| **Sorted Set** | Không trùng, sắp xếp theo score | Leaderboard, ranking, scheduling |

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

### Q3: Kiểu dữ liệu bên trong List và Set là gì? Có phải cùng kiểu không?

Tất cả value ở mức phần tử trong Redis đều là **binary-safe string** — một chuỗi bytes. Khi lưu số `42`, Redis lưu chuỗi `"42"`. `"true"` cũng không phải boolean mà là string.

Các phần tử **không bắt buộc cùng kiểu**, vì bản chất tất cả đều là string:
```redis
SADD myset "hello" "42" "3.14" "true"
-- Redis lưu: {"hello", "42", "3.14", "true"} — tất cả là string
```

Tuy nhiên trong thực tế nên giữ cùng một ý nghĩa dữ liệu trong một key để dễ quản lý.

Set phân biệt trùng lặp bằng **so sánh chính xác chuỗi bytes**. `"42"` và `"42"` → trùng. `"42"` và `" 42"` → khác nhau (có dấu cách). `"Hello"` và `"hello"` → khác nhau (hoa/thường).

Command `INCR` vẫn tăng số được vì nó nội bộ **parse string → integer → tăng → chuyển lại string**. Nếu value không parse được (ví dụ `"hello"`) → Redis trả lỗi.

---

### Q4: `user:1:friends` là gì? SINTER, SUNION, SDIFF hoạt động ra sao?

`user:1:friends` chỉ là **tên key** (string). Dấu `:` là quy ước đặt tên phổ biến để tạo namespace: `user / 1 / friends` (loại / id / thuộc tính). Redis không hiểu dấu `:` — đây chỉ là chuỗi ký tự.

Các command `SINTER`, `SUNION`, `SDIFF` nhận **2 hoặc nhiều key** làm tham số, Redis đọc Set ở từng key rồi thực hiện phép toán:

```
SINTER user:1:friends user:2:friends
       ───────┬──────  ───────┬──────
              │               │
        {"A","B","C"}   {"B","C","D"}
              │               │
              └───── ∩ ───────┘
                     │
                 {"B","C"}     ← phần tử có MẶT trong CẢ HAI
```

---

### Q5: Tại sao nói database truyền thống phải viết query phức tạp hơn Redis cho phép toán tập hợp?

So sánh cụ thể tìm bạn chung:

**SQL** — cần JOIN bảng `friendships` với chính nó:
```sql
SELECT f1.friend_id FROM friendships f1
INNER JOIN friendships f2 ON f1.friend_id = f2.friend_id
WHERE f1.user_id = 1 AND f2.user_id = 2;
```

**Redis** — 1 command, dữ liệu trong RAM:
```redis
SINTER user:1:friends user:2:friends
```

Tuy nhiên SQL mạnh hơn khi cần query có điều kiện phức tạp (bạn chung ở cùng thành phố, online trong 7 ngày), có transaction ACID đầy đủ, và dùng disk rẻ hơn RAM. Mỗi công cụ có thế mạnh riêng.

---

**Bài trước:** [Bài 02 - Cài đặt và cấu hình Redis](../02-cai-dat-va-cau-hinh/bai-hoc.md)
**Bài tiếp theo:** [Bài 04 - Kiểu dữ liệu nâng cao](../04-kieu-du-lieu-nang-cao/bai-hoc.md)
