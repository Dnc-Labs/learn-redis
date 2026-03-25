# Bài 08: Transaction và Lua Script

> **Trạng thái:** Hoàn thành

---

## Bài toán

Chuyển tiền: user A chuyển 100đ cho user B. Cần đảm bảo cả trừ tiền A và cộng tiền B đều thành công — không được mất tiền giữa chừng.

```redis
DECRBY balance:A 100
INCRBY balance:B 100
```

2 command riêng lẻ → nếu crash giữa chừng hoặc client khác chen vào → data sai.

---

## 1. Transaction — MULTI / EXEC

```redis
MULTI                      -- Bắt đầu transaction
DECRBY balance:A 100       -- Queued (chưa chạy)
INCRBY balance:B 100       -- Queued (chưa chạy)
EXEC                       -- Chạy tất cả cùng lúc
```

Giữa `MULTI` và `EXEC`, command được **xếp hàng** chứ chưa chạy. Khi `EXEC` → Redis chạy **tất cả liên tiếp**, không command nào của client khác chen vào giữa.

### Redis Transaction KHÔNG có rollback

Khác với database, nếu 1 command trong transaction lỗi, Redis **vẫn chạy các command còn lại** — không rollback:

```redis
MULTI
SET name "Avada"           -- OK
INCR name                  -- Lỗi! (name là string, không phải số)
EXEC
-- name vẫn = "Avada" ← command 1 đã chạy, không rollback
```

Redis Transaction chỉ đảm bảo **isolation** (không ai chen vào giữa), **không có rollback**.

### Crash giữa transaction thì sao?

- **AOF bật:** Redis detect AOF không hoàn chỉnh → bỏ cả transaction chưa hoàn thành → data quay về trạng thái trước MULTI.
- **Chỉ có RDB:** Snapshot cuối không có transaction đang chạy → data cũng an toàn, nhưng mất data giữa 2 lần snapshot.

### Transaction có block luồng không?

**Có, nhưng chỉ lúc EXEC.** Khi đang MULTI → command chỉ queued, không block. Đến EXEC → chạy tất cả liên tiếp trên main thread → block các request khác cho đến khi xong. Thường transaction chỉ vài command → block không đáng kể.

---

## 2. WATCH — Optimistic Locking

Vấn đề: Transaction không cho **đọc giá trị rồi quyết định** bên trong, vì command trong MULTI chỉ queued chứ không trả kết quả.

`WATCH` giải quyết bằng cách theo dõi key:

```redis
WATCH balance:A            -- Theo dõi key này
GET balance:A              → 500 (đọc ngoài MULTI)

-- Code: if balance >= 100 thì mới chạy
MULTI
DECRBY balance:A 100
INCRBY balance:B 100
EXEC
```

Nếu **client khác thay đổi** `balance:A` giữa WATCH và EXEC → EXEC trả `nil` → **transaction bị hủy**. Client phải retry lại từ đầu.

Gọi là **optimistic locking**: cứ thử chạy, nếu có conflict thì hủy + retry.

---

## 3. Lua Script — Giải pháp cho logic phức tạp

Lua Script chạy **atomic trên main thread** — đọc, kiểm tra, quyết định, thực hiện tất cả trong 1 khối không ai chen vào.

### Ví dụ: Rate Limiting (giới hạn 10 request/phút)

```lua
-- KEYS[1] = rate:user:123
-- ARGV[1] = 10 (limit)
-- ARGV[2] = 60 (window 60 giây)

local current = redis.call('GET', KEYS[1])

if current == false then
    -- Chưa có key → lần gọi đầu tiên
    redis.call('SET', KEYS[1], 1, 'EX', ARGV[2])
    return 1
end

if tonumber(current) >= tonumber(ARGV[1]) then
    -- Vượt limit → từ chối
    return 0
end

-- Chưa vượt limit → tăng counter
redis.call('INCR', KEYS[1])
return 1
```

```redis
EVAL "script trên" 1 rate:user:123 10 60
→ 1 (cho phép)
→ 0 (từ chối — đã vượt 10 lần/phút)
```

### Tại sao cần Lua thay vì command riêng lẻ?

Redis đơn luồng — mỗi command chạy riêng atomic. Nhưng **giữa 2 command** của cùng 1 client, command của client khác chen vào được:

```
Client A: GET rate:user:123 → 9
Client B:                        GET rate:user:123 → 9
Client A:                                               INCR → 10
Client B:                                                          INCR → 11 ← vượt limit!
```

Lua Script gom lại thành **1 khối atomic**, không ai chen vào.

### So sánh WATCH vs Lua Script

| | WATCH | Lua Script |
|--|-------|-----------|
| Logic phức tạp | Khó — chỉ detect conflict, logic ở client | **Dễ** — if/else, loop ngay trong script |
| Conflict cao | Retry nhiều lần → chậm | **Không cần retry** — atomic |
| Network round-trip | Nhiều lần (WATCH → GET → MULTI → EXEC) | **1 lần** (gửi script, nhận kết quả) |

**Thực tế:** Lua Script được dùng phổ biến hơn. WATCH chỉ phù hợp khi logic đơn giản và conflict ít.

### Lưu ý: giữ Lua Script ngắn gọn

Lua Script chạy trên main thread → **block toàn bộ Redis** cho đến khi xong. Các request khác vẫn gửi đến được (network nhận), nhưng nằm **xếp hàng trong queue** đợi script xong:

```
Lua Script đang chạy (5ms)
    │
    ├─ Client B gửi GET name      → xếp hàng, đợi
    ├─ Client C gửi SET foo "bar" → xếp hàng, đợi
    ├─ Client D gửi INCR counter  → xếp hàng, đợi
    │
Lua Script xong
    │
    ├─ Xử lý GET name (Client B)
    ├─ Xử lý SET foo "bar" (Client C)
    └─ Xử lý INCR counter (Client D)
```

Script 5ms → không sao. Script 5 giây → toàn bộ Redis đứng im 5 giây → client timeout → hệ thống sập.

---

## Câu hỏi phát sinh

### Q1: Transaction crash giữa chừng, data có bị thay đổi một nửa không?

Không. Với AOF bật (config hiện tại), Redis detect AOF không hoàn chỉnh → bỏ cả transaction chưa hoàn thành → data quay về trạng thái trước MULTI.

### Q2: Transaction có block luồng không?

Có, nhưng chỉ lúc EXEC chạy các command. Giai đoạn MULTI → queue command thì không block. Thường transaction chỉ vài command nên block không đáng kể.

### Q3: Redis đơn luồng, sao có trường hợp client đọc cùng lúc?

Redis xử lý **từng command một** — không có 2 command chạy cùng lúc. Nhưng **giữa 2 command riêng lẻ** của cùng 1 client, Redis xử lý command của client khác. Đơn luồng = mỗi command atomic, nhưng logic cần nhiều command thì giữa chúng vẫn bị chen. Lua Script gom nhiều command thành **1 khối atomic**.

### Q4: Block cụ thể là gì?

Block = main thread đang bận → **không thực thi bất kỳ lệnh nào** (cả đọc lẫn ghi). Request từ client vẫn gửi đến được (network nhận), nhưng nằm **xếp hàng trong queue** đợi đến khi xong mới được xử lý.

---

**Bài trước:** [Bài 07 - Pub/Sub](../07-pub-sub/bai-hoc.md)
**Bài tiếp theo:** [Bài 09 - Cache Strategies](../09-cache-strategies/bai-hoc.md)
