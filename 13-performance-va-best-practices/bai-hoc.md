# Bài 13: Performance và Best Practices

> Đo lường hiệu năng, tránh các "performance killer", và best practices khi dùng Redis trong production.

---

## 1. Đo lường Performance

### 1.1. `redis-benchmark`

Tool có sẵn trong Redis, dùng để stress test:

```bash
redis-benchmark -h 127.0.0.1 -p 6379 -c 50 -n 100000
```

- `-c 50` — 50 client đồng thời
- `-n 100000` — tổng 100k request
- Chạy từng lệnh (SET, GET, LPUSH...) và cho kết quả **requests/second** + latency

### 1.2. `SLOWLOG`

Ghi lại các lệnh chạy chậm hơn ngưỡng (mặc định 10ms):

```bash
# Xem config
CONFIG GET slowlog-log-slower-than   # đơn vị microsecond (10000 = 10ms)
CONFIG GET slowlog-max-len           # giữ tối đa bao nhiêu entry

# Xem slow log
SLOWLOG GET 10    # lấy 10 entry gần nhất
SLOWLOG LEN       # tổng số entry
SLOWLOG RESET     # xoá log
```

### 1.3. `INFO` command

```bash
INFO stats          # tổng request, hit/miss, keyspace...
INFO memory         # RAM usage
INFO commandstats   # thống kê từng lệnh (calls, usec)
```

### 1.4. Cache Hit Ratio

Tỷ lệ request **tìm thấy data** trong cache:

```
Hit Ratio = keyspace_hits / (keyspace_hits + keyspace_misses) × 100%
```

**Ví dụ:** 1000 request, 850 hit, 150 miss → hit ratio = **85%**

```bash
INFO stats
# keyspace_hits:850
# keyspace_misses:150
```

**Đánh giá:**

| Hit Ratio | Đánh giá |
|-----------|----------|
| > 95% | Tuyệt vời |
| 90–95% | Tốt |
| 80–90% | Chấp nhận được, có thể tối ưu thêm |
| < 80% | Có vấn đề — cần kiểm tra TTL, cache strategy, key design |

**Hit ratio thấp thường do:**
- TTL quá ngắn → key hết hạn liên tục
- Cache không đúng data hay truy cập
- Key bị evict do hết RAM

---

## 2. Những lệnh "Performance Killer"

> Pattern chung: **tránh các lệnh O(N) trên dataset lớn** — Redis single-thread → block = chết.

### 2.1. `KEYS *` — Kẻ giết server số 1

```bash
# ❌ O(N) — scan hết toàn bộ keyspace, blocking
KEYS user:*

# ✅ Thay thế: SCAN — quét từng batch, không block
SCAN 0 MATCH user:* COUNT 100
```

### 2.2. `SMEMBERS`, `HGETALL`, `LRANGE 0 -1` trên collection lớn

```bash
# ❌ Trả hết toàn bộ collection 1 lần
SMEMBERS huge_set
HGETALL huge_hash
LRANGE my_list 0 -1

# ✅ Thay thế: dùng SCAN variant hoặc phân trang
SSCAN huge_set 0 COUNT 100
HSCAN huge_hash 0 COUNT 100
LRANGE my_list 0 99              # phân trang
```

### 2.3. `DEL` trên Big Key

```bash
# ❌ Synchronous — block khi xoá collection lớn
DEL huge_sorted_set

# ✅ Thay thế: UNLINK — xoá async, không block main thread
UNLINK huge_sorted_set
```

### 2.4. `FLUSHDB` / `FLUSHALL`

```bash
# ❌ Synchronous — block toàn bộ
FLUSHALL

# ✅ Ít nhất dùng ASYNC
FLUSHALL ASYNC
```

---

## 3. Tại sao Redis single-thread mà vẫn nhanh?

1. **In-memory** — data trên RAM, nhanh hơn disk hàng nghìn lần
2. **Non-blocking I/O (epoll/kqueue)** — I/O multiplexing xử lý hàng nghìn connection trên 1 thread
3. **Không context switch** — single-thread = không tốn chi phí chuyển thread, không cần lock/mutex
4. **Cấu trúc dữ liệu tối ưu** — hash table, skip list, ziplist... hầu hết O(1) hoặc O(log N)
5. **Không overhead SQL** — không parse query, không join, không transaction log phức tạp

> Kết quả: **100k–200k request/second** trên 1 core bình thường.

**Lưu ý:** Từ Redis 6.0, dùng **multi-thread cho I/O** (đọc/ghi network), nhưng **xử lý command vẫn single-thread** → vẫn đảm bảo atomic.

---

## 4. Best Practices

### 4.1. Key Design

**Đặt tên có convention rõ ràng:**

```bash
# ✅ Tốt — namespace, phân cấp rõ
user:1001:profile
order:2024:abc123
session:token:xyz789

# ❌ Tệ
u1001
abc123
data
```

**Quy tắc:**
- Dùng `:` làm separator (convention chung)
- Prefix theo object type → dễ `SCAN` theo nhóm
- Không quá dài (key cũng tốn RAM) — nên dưới **100 bytes**
- Không quá ngắn đến mức không hiểu

**Luôn đặt TTL:**

```bash
# ✅
SET session:abc "data" EX 3600       # hết hạn sau 1h

# ❌ Key sống mãi → RAM đầy dần
SET session:abc "data"
```

### 4.2. Memory

**Tránh Big Key:**

| Kiểu | Big key là khi |
|-------|---------------|
| String | > 1 MB |
| Hash/Set/List/ZSet | > 10,000 phần tử |

Big key gây ra: `DEL` block lâu, replication lag, memory fragmentation.

**Phát hiện:**

```bash
redis-cli --bigkeys     # scan toàn bộ DB, tìm key lớn nhất mỗi loại
```

**Giải pháp — chia nhỏ (sharding thủ công):**

```bash
# ❌ 1 hash chứa 1 triệu user
HSET users 1001 "..." 1002 "..." ...

# ✅ Chia thành nhiều hash nhỏ
HSET users:0 1001 "..."      # user_id % 100 = bucket
HSET users:1 1002 "..."
```

**Chọn đúng kiểu dữ liệu:**

```bash
# ❌ Lưu object bằng String JSON — tốn RAM, không query được field
SET user:1001 '{"name":"Cuong","age":26,"email":"cuong@test.com"}'

# ✅ Dùng Hash — tiết kiệm RAM hơn (ziplist encoding), query từng field
HSET user:1001 name "Cuong" age 26 email "cuong@test.com"
HGET user:1001 name    # chỉ lấy 1 field
```

### 4.3. Connection

**Luôn dùng Connection Pool:**

```
# ❌ Mỗi request tạo connection mới → overhead TCP handshake
connect → command → disconnect → connect → command → disconnect

# ✅ Dùng pool — tái sử dụng connection
pool (10 connections) → command → trả về pool → command → trả về pool
```

**Dùng Pipeline khi gửi nhiều lệnh:**

```bash
# ❌ 100 lệnh = 100 round trip
GET key1 → response
GET key2 → response
...

# ✅ Pipeline — gộp 100 lệnh = 1 round trip
PIPELINE:
  GET key1
  GET key2
  ...
EXEC → tất cả response cùng lúc
```

---

## Câu hỏi phát sinh

### Cache hit ratio là gì?

Tỷ lệ phần trăm request tìm thấy data trong cache:
- **Hit** — key tồn tại, Redis trả về data
- **Miss** — key không tồn tại, trả về nil → app phải query DB

```
Hit Ratio = hits / (hits + misses) × 100%
```

> Nên đạt trên **90%**. Dưới 80% cần xem lại TTL, cache strategy, key design.
