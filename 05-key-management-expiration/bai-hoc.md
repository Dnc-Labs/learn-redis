# Bài 05: Key Management và Expiration

> **Trạng thái:** Hoàn thành

---

## Tại sao cần quản lý Key?

Redis lưu mọi thứ trong RAM — RAM có giới hạn. Nếu không quản lý key:
- Key cũ **chất đống**, tốn RAM vô ích
- Không tìm được key nào đang tồn tại
- Cache **không tự dọn**, phải restart Redis

Key management giúp **biết mình đang có gì**, expiration giúp Redis **tự dọn rác**.

---

## 1. Tìm Key — KEYS vs SCAN

### KEYS — Đơn giản nhưng nguy hiểm

```redis
KEYS *                -- Tất cả key
KEYS user:*           -- Key bắt đầu bằng "user:"
KEYS session:1???     -- session: + 4 ký tự bất kỳ
KEYS *:email          -- Key kết thúc bằng ":email"
```

**Vì sao `KEYS` nguy hiểm trên production?**

Redis là single-threaded → `KEYS` quét **toàn bộ** keyspace trong 1 lượt → **mọi request khác bị block** cho đến khi quét xong. 10 triệu key → block vài trăm ms. 100 triệu key → vài giây → client timeout → hệ thống sập.

→ **Cấm dùng trên production**, chỉ dùng khi dev/debug.

### SCAN — Thay thế an toàn

```redis
SCAN 0 MATCH user:* COUNT 10
→ 1) "17"           ← cursor cho lần gọi tiếp
   2) 1) "user:1"
      2) "user:3"

SCAN 17 MATCH user:* COUNT 10
→ 1) "0"            ← cursor = 0 → đã duyệt hết
   2) 1) "user:5"
```

**SCAN không tự chạy tiếp** — client phải tự gọi từng lần bằng cursor trả về. Giữa mỗi lần gọi, Redis rảnh tay xử lý request khác → không block.

```python
cursor = 0
keys = []
while True:
    cursor, batch = redis.scan(cursor, match="user:*", count=10)
    keys.extend(batch)
    if cursor == 0:   # hết rồi
        break
```

| | KEYS | SCAN |
|--|------|------|
| Cách hoạt động | Quét **toàn bộ** 1 lần | Quét **từng batch** nhỏ |
| Block Redis | **Có** | **Không** — trả lại quyền giữa các batch |
| Production | **Cấm dùng** | **An toàn** |
| Kết quả | Chính xác | Có thể **trùng lặp** (client tự dedup) |

**COUNT** là gợi ý (hint), không phải giới hạn cứng — Redis có thể trả nhiều hoặc ít hơn.

---

## 2. Kiểm tra Key

```redis
-- Key có tồn tại không?
EXISTS user:1              → 1 (có)
EXISTS user:999            → 0 (không)
EXISTS user:1 user:2 user:3   → 3 (cả 3 đều tồn tại)

-- Xem kiểu dữ liệu
TYPE user:1                → string
TYPE orders                → stream
TYPE cafes                 → zset

-- Xem encoding bên trong
OBJECT ENCODING user:1     → "embstr"    (string ngắn)
OBJECT ENCODING counter     → "int"       (số nguyên)
```

---

## 3. Đổi tên Key

```redis
RENAME old-key new-key            -- Ghi đè nếu new-key đã tồn tại
RENAMENX old-key new-key          -- Chỉ đổi nếu new-key chưa tồn tại (an toàn hơn)
```

---

## 4. Xóa Key — DEL vs UNLINK

```redis
DEL user:1                 -- Xóa ngay trên main thread
UNLINK user:1              -- Đánh dấu xóa, dọn ở background thread
```

| | DEL | UNLINK |
|--|-----|--------|
| Cách xóa | **Ngay lập tức** trên main thread | **Đánh dấu xóa**, background thread dọn |
| Block Redis | **Có** — key lớn (Hash 1 triệu field) → block lâu | **Không** |
| Khi nào dùng | Key nhỏ | Key lớn hoặc xóa nhiều key |

Thực tế nhiều team chọn **luôn dùng `UNLINK`** cho an toàn, vì key nhỏ thì `UNLINK` cũng nhanh tương đương `DEL`.

---

## 5. Expiration (TTL) — Tự động xóa key

### Đặt thời gian sống

```redis
-- Đặt TTL khi SET
SET token "abc123" EX 60        -- Hết hạn sau 60 giây
SET token "abc123" PX 60000     -- Đơn vị millisecond

-- Đặt TTL cho key đã tồn tại
EXPIRE user:session 1800        -- 1800 giây (30 phút)
PEXPIRE user:session 1800000    -- Millisecond

-- Đặt thời điểm hết hạn cụ thể (Unix timestamp)
EXPIREAT user:session 1711929600
PEXPIREAT user:session 1711929600000
```

### Kiểm tra TTL

```redis
TTL user:session         → 1500    (còn 1500 giây)
TTL user:name            → -1      (key tồn tại, KHÔNG có TTL — sống mãi)
TTL user:ghost           → -2      (key KHÔNG tồn tại)

PTTL user:session        → 1500000 (millisecond)
```

| Giá trị TTL | Ý nghĩa |
|--------------|----------|
| **> 0** | Còn X giây nữa hết hạn |
| **-1** | Key tồn tại nhưng **không có TTL** (persistent) |
| **-2** | Key **không tồn tại** |

### Xóa TTL

```redis
PERSIST user:session       -- Biến key thành persistent (sống mãi)
TTL user:session           → -1
```

### Lưu ý quan trọng: SET mới sẽ xóa TTL!

```redis
SET token "abc" EX 60       -- TTL = 60s
SET token "xyz"             -- SET mới → TTL bị XÓA!
TTL token                   → -1     ← TTL biến mất!

-- Giải pháp: dùng KEEPTTL
SET token "xyz" KEEPTTL
TTL token                   → vẫn còn TTL cũ
```

- **Không ảnh hưởng TTL:** `INCR`, `LPUSH`, `HSET`, `SADD`, `ZADD`... (chỉ thay đổi value)
- **Xóa TTL:** `SET`, `GETSET`, `RENAME` (ghi đè toàn bộ key)

---

## 6. Redis xóa key hết hạn như thế nào?

Redis dùng **2 chiến lược kết hợp**:

### Lazy deletion (xóa lười)

Client truy cập key → Redis kiểm tra TTL → hết hạn → xóa → trả `nil`.

**Vấn đề:** Key hết hạn nhưng không ai truy cập → **vẫn nằm trong RAM**.

### Active expiration (xóa chủ động)

Redis chạy **10 lần/giây** (mỗi 100ms):
1. Random chọn **20 key** có TTL
2. Xóa những key đã hết hạn
3. Nếu **> 25%** trong 20 key đã hết hạn → lặp lại ngay (có time limit)
4. Nếu **< 25%** → dừng, đợi 100ms tiếp

```
Mỗi 100ms:
  ┌─ Random 20 key có TTL
  │   ├─ 6 key hết hạn → XÓA
  │   └─ 14 key còn sống
  │
  └─ 6/20 = 30% > 25% → lặp lại ngay
      ┌─ Random 20 key khác
      │   ├─ 3 key hết hạn → XÓA
      │   └─ 17 key còn sống
      │
      └─ 3/20 = 15% < 25% → DỪNG, đợi 100ms tiếp
```

**Key hết hạn nhưng chưa bị dọn vẫn tốn RAM** — chỉ mất khi lazy hoặc active expiration xử lý tới.

---

## 7. Khi Redis đầy RAM — Eviction Policy

2 chiến lược trên chỉ xóa key **đã hết hạn**. Khi RAM **đầy thật sự**, Redis dùng cơ chế khác: **maxmemory-policy**.

```
maxmemory 256mb
```

Khi chạm giới hạn, Redis **xóa key** (evict) theo policy được cấu hình:

| Policy | Cách chọn key để xóa |
|--------|----------------------|
| **noeviction** | **Không xóa** — trả lỗi khi đầy (mặc định) |
| **allkeys-lru** | Xóa key **ít được dùng gần đây nhất** (phổ biến nhất cho cache) |
| **volatile-lru** | Giống LRU nhưng chỉ xóa key **có TTL** |
| **allkeys-random** | Random xóa key bất kỳ |
| **volatile-ttl** | Xóa key có **TTL ngắn nhất** trước |

Lưu ý: evict = **xóa luôn khỏi RAM**, mất hẳn. Nếu Redis là cache thì không sao (data gốc còn trong database). Nếu Redis là primary storage → **mất data thật**.

---

## Tóm tắt command

### Key Management

| Command | Nghĩa | Lưu ý |
|---------|--------|-------|
| **KEYS** pattern | Tìm key | **Cấm production** — block Redis |
| **SCAN** cursor MATCH pattern COUNT n | Tìm key theo batch | An toàn, client tự gọi từng lần |
| **EXISTS** key | Key có tồn tại? | Trả 1/0 |
| **TYPE** key | Kiểu dữ liệu | string, list, set, hash, zset, stream |
| **RENAME** key newkey | Đổi tên | Ghi đè nếu newkey đã tồn tại |
| **RENAMENX** key newkey | Đổi tên an toàn | Chỉ đổi nếu newkey chưa tồn tại |
| **DEL** key | Xóa (sync) | Block nếu key lớn |
| **UNLINK** key | Xóa (async) | Không block |

### Expiration

| Command | Nghĩa | Đơn vị |
|---------|--------|--------|
| **EXPIRE** key seconds | Đặt TTL | Giây |
| **PEXPIRE** key ms | Đặt TTL | Millisecond |
| **EXPIREAT** key timestamp | Đặt thời điểm hết hạn | Unix timestamp (giây) |
| **TTL** key | Xem TTL còn lại | Giây |
| **PTTL** key | Xem TTL còn lại | Millisecond |
| **PERSIST** key | Xóa TTL | Key sống mãi |
| SET key value **EX** s | SET kèm TTL | Giây |
| SET key value **PX** ms | SET kèm TTL | Millisecond |
| SET key value **KEEPTTL** | SET giữ TTL cũ | — |

---

## Câu hỏi phát sinh

### Q1: SCAN có tự chạy tiếp không hay phải gọi thủ công?

**Phải tự gọi từng lần.** Redis trả kết quả + cursor, client phải gọi `SCAN` lại với cursor đó. Redis không tự chạy tiếp. Giữa mỗi lần gọi, Redis rảnh tay xử lý request khác — đó là lý do không block.

### Q2: Key hết hạn nhưng chưa bị dọn có tốn RAM không?

**Có.** Key hết hạn vẫn nằm trong RAM cho đến khi bị lazy deletion (client truy cập) hoặc active expiration (random trúng) xử lý tới.

### Q3: Redis bị đầy RAM thì xử lý thế nào? Có dùng lazy + active expiration không?

**Không.** 2 chiến lược đó chỉ xóa key đã hết hạn. Khi đầy RAM, Redis dùng **eviction policy** (maxmemory-policy) — xóa key theo rule được cấu hình (LRU, random, volatile-ttl...). Evict = xóa luôn khỏi RAM, mất hẳn.

---

**Bài trước:** [Bài 04 - Kiểu dữ liệu nâng cao](../04-kieu-du-lieu-nang-cao/bai-hoc.md)
**Bài tiếp theo:** [Bài 06 - Persistence (RDB, AOF)](../06-persistence/bai-hoc.md)
