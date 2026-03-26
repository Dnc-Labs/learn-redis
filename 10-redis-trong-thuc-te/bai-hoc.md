# Bài 10: Redis trong thực tế

> **Trạng thái:** Hoàn thành

---

## 1. Session Management

### Bài toán

Khi user login, server tạo session để nhớ "user này đã đăng nhập". Nếu lưu session trong **RAM của server**, khi có nhiều server + load balancer → request đầu vào Server A (có session), request sau vào Server B (không có session) → user bị logout.

### Giải pháp: Redis làm nơi lưu session chung

```
User login → Load Balancer → Server A → Lưu session vào Redis

User request tiếp → Load Balancer → Server B → Check Redis → CÓ session → OK!
```

Redis là nơi chung — server nào cũng đọc được. Thêm bao nhiêu server cũng không ảnh hưởng.

### Command

```redis
-- Login: tạo session, tự hết hạn sau 30 phút
SET session:abc123 '{"userId":1,"name":"Avada"}' EX 1800

-- Mỗi request: check session
GET session:abc123

-- Logout: xóa session
DEL session:abc123
```

---

## 2. Rate Limiting — Giới hạn request

### Bài toán

Giới hạn user gọi API **10 lần / phút** để chống spam, DDoS.

### Cách đơn giản: INCR + EXPIRE

```redis
INCR rate:user:123          -- Tăng counter
EXPIRE rate:user:123 60     -- Hết hạn sau 60 giây
```

**Vấn đề:** Nếu Redis crash giữa `INCR` và `EXPIRE` → key không bao giờ hết hạn → user bị block vĩnh viễn. Giữa 2 command cũng có thể bị chen bởi client khác.

### Cách tốt nhất: Lua Script (atomic)

```lua
-- KEYS[1] = rate:user:123
-- ARGV[1] = 10 (limit)
-- ARGV[2] = 60 (window 60 giây)

local current = redis.call('GET', KEYS[1])

if current == false then
    redis.call('SET', KEYS[1], 1, 'EX', ARGV[2])
    return 1
end

if tonumber(current) >= tonumber(ARGV[1]) then
    return 0
end

redis.call('INCR', KEYS[1])
return 1
```

Lua Script đảm bảo atomic — check + tăng counter trong 1 khối, không ai chen vào.

---

## 3. Leaderboard — Bảng xếp hạng

### Bài toán

Game triệu người chơi, cần xếp hạng theo điểm, lấy top 10, xem rank của 1 user.

### Giải pháp: Sorted Set

Sorted Set tự sắp xếp theo score — phù hợp hoàn hảo cho leaderboard.

```redis
-- Thêm điểm cho player
ZADD leaderboard 1500 "player:1"
ZADD leaderboard 2300 "player:2"
ZADD leaderboard 1800 "player:3"
ZADD leaderboard 3000 "player:4"

-- Top 3 điểm cao nhất (REV = giảm dần)
ZREVRANGE leaderboard 0 2 WITHSCORES
→ "player:4" 3000
→ "player:2" 2300
→ "player:3" 1800

-- Xem rank của 1 player (0-based, REV = rank cao nhất = 0)
ZREVRANK leaderboard "player:1"
→ 3  (hạng 4)

-- Update điểm (ZADD tự ghi đè nếu member đã tồn tại)
ZADD leaderboard 5000 "player:1"
ZREVRANK leaderboard "player:1"
→ 0  (hạng 1!)
```

Triệu player mà lấy top 10, xem rank → **O(log N)** — cực nhanh. Database phải `ORDER BY score DESC LIMIT 10` → nặng hơn nhiều.

---

## Câu hỏi phát sinh

### Q1: Lưu session trong memory server là gì?

Khi user login, server tạo session object lưu trong **RAM của chính server đó**. Request tiếp theo nếu load balancer đẩy sang server khác → server đó không có session → user bị logout. Redis giải quyết bằng cách làm nơi lưu chung giữa các server.

### Q2: Tại sao không dùng List cho leaderboard?

List lưu theo **thứ tự chèn**, không tự sắp xếp theo điểm. Mỗi lần update điểm phải tự tìm vị trí đúng → phức tạp. Sorted Set tự sắp xếp theo score, lấy top N và xem rank đều O(log N).

---

**Bài trước:** [Bài 09 - Cache Strategies](../09-cache-strategies/bai-hoc.md)
**Bài tiếp theo:** [Bài 11 - Replication và Sentinel](../11-replication-va-sentinel/bai-hoc.md)
