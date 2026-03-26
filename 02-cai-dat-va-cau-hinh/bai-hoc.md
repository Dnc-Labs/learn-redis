# Bài 02: Cài Đặt và Cấu Hình Redis (Docker)

---

## 1. Tổng quan

Thay vì cài Redis trực tiếp lên máy, ta sử dụng **Docker** để:
- Không làm "bẩn" hệ thống
- Dễ dàng tạo/xóa/thay đổi version
- Môi trường giống nhau trên mọi máy
- Dễ mở rộng sang multi-node khi học Replication, Cluster

---

## 2. Giải thích file Docker Compose

File `docker-compose.yml` nằm ở thư mục gốc, gồm 2 service:

### 2.1. Service `redis` — Redis Server

```yaml
redis:
  image: redis:7-alpine          # Image chính thức, bản Alpine (nhẹ ~13MB)
  container_name: learn-redis
  ports:
    - "6379:6379"                 # Map port mặc định của Redis
  volumes:
    - redis-data:/data            # Persist dữ liệu vào Docker volume
  command: redis-server --appendonly yes --requirepass redis123
  restart: unless-stopped
```

**Giải thích các option trong `command`:**

| Option | Ý nghĩa |
|--------|----------|
| `--appendonly yes` | Bật **AOF** persistence — mỗi lệnh ghi đều được log ra file, giúp dữ liệu không mất khi container restart |
| `--requirepass redis123` | Đặt **password** cho Redis. Client phải gửi `AUTH redis123` trước khi thao tác |

### 2.2. Service `redis-insight` — Giao diện UI

```yaml
redis-insight:
  image: redis/redisinsight:latest   # Tool UI chính thức của Redis
  container_name: redis-insight
  ports:
    - "5540:5540"                     # Truy cập qua trình duyệt
  depends_on:
    - redis                           # Đảm bảo Redis khởi động trước
```

**RedisInsight** là công cụ GUI chính thức của Redis, cho phép:
- Xem toàn bộ key/value trực quan
- Chạy command trực tiếp (tương tự redis-cli)
- Monitor command đang chạy real-time
- Phân tích memory usage

---

## 3. Thực hành: Khởi động Redis

### Bước 1: Chạy Docker Compose

```bash
docker compose up -d
```

Kết quả mong đợi:
```
✔ Container learn-redis    Started
✔ Container redis-insight   Started
```

### Bước 2: Kiểm tra container đang chạy

```bash
docker compose ps
```

### Bước 3: Kết nối Redis CLI

```bash
docker exec -it learn-redis redis-cli
```

Sau khi vào redis-cli, cần xác thực:

```redis
127.0.0.1:6379> AUTH redis123
OK
```

Thử một vài command cơ bản:

```redis
127.0.0.1:6379> PING
PONG

127.0.0.1:6379> SET hello "Xin chào Redis"
OK

127.0.0.1:6379> GET hello
"Xin chào Redis"

127.0.0.1:6379> DEL hello
(integer) 1
```

### Bước 4: Truy cập RedisInsight UI

Mở trình duyệt, truy cập:

```
http://localhost:5540
```

**Cấu hình kết nối trong RedisInsight:**

| Field | Giá trị |
|-------|---------|
| Host | `redis` (tên service trong Docker network) hoặc `host.docker.internal` |
| Port | `6379` |
| Password | `redis123` |
| Name | `Learn Redis` (tên tùy chọn) |

> **Lưu ý:** Vì RedisInsight chạy trong cùng Docker network với Redis, dùng hostname `redis` (tên service) thay vì `localhost`.

---

## 4. Các command quản lý cơ bản

### 4.1. Quản lý Docker

```bash
# Khởi động
docker compose up -d

# Dừng (giữ dữ liệu)
docker compose stop

# Dừng và xóa container (dữ liệu trong volume vẫn còn)
docker compose down

# Dừng, xóa container VÀ xóa volume (mất hết dữ liệu)
docker compose down -v

# Xem log
docker compose logs redis
docker compose logs -f redis     # Follow log real-time
```

### 4.2. Redis CLI — Các command thông tin hệ thống

```redis
-- Kiểm tra kết nối
PING

-- Xem thông tin server
INFO server

-- Xem thông tin memory
INFO memory

-- Xem tất cả cấu hình
CONFIG GET *

-- Xem cấu hình cụ thể
CONFIG GET maxmemory
CONFIG GET appendonly

-- Thay đổi cấu hình runtime (không cần restart)
CONFIG SET maxmemory 100mb

-- Xem số lượng key trong database hiện tại
DBSIZE

-- Xem tất cả key (CHỈ dùng khi học, KHÔNG dùng production)
KEYS *

-- Xóa tất cả key trong database hiện tại
FLUSHDB

-- Xóa tất cả key trong tất cả database
FLUSHALL
```

---

## 5. Cấu hình Redis quan trọng

### 5.1. Database

Redis mặc định có **16 database** (đánh số từ 0 đến 15). Mặc định kết nối vào database `0`.

```redis
-- Chuyển sang database 1
SELECT 1

-- SET key ở database 1
SET test "database 1"

-- Quay lại database 0
SELECT 0

-- Key "test" không tồn tại ở database 0
GET test
(nil)
```

> **Thực tế:** Trong production, người ta thường chỉ dùng database `0` và phân biệt dữ liệu bằng **prefix** của key (ví dụ: `user:1:name`, `product:100:price`).

### 5.2. Memory

```redis
-- Xem bộ nhớ đang sử dụng
INFO memory

-- Giới hạn bộ nhớ tối đa
CONFIG SET maxmemory 256mb

-- Chính sách xóa key khi đầy bộ nhớ (eviction policy)
CONFIG SET maxmemory-policy allkeys-lru
```

**Các eviction policy phổ biến:**

| Policy | Mô tả |
|--------|--------|
| `noeviction` | Không xóa, trả lỗi khi đầy (mặc định) |
| `allkeys-lru` | Xóa key ít được truy cập nhất (phổ biến nhất) |
| `allkeys-lfu` | Xóa key ít được truy cập thường xuyên nhất |
| `volatile-lru` | Chỉ xóa key có TTL, ưu tiên ít truy cập |
| `allkeys-random` | Xóa key ngẫu nhiên |
| `volatile-ttl` | Xóa key có TTL gần hết hạn nhất |

> **Khuyến nghị:** Dùng `allkeys-lru` cho hầu hết trường hợp caching.

### 5.3. Persistence

```redis
-- Kiểm tra AOF đang bật chưa
CONFIG GET appendonly
1) "appendonly"
2) "yes"

-- Kiểm tra chính sách ghi AOF
CONFIG GET appendfsync
1) "appendfsync"
2) "everysec"          -- Ghi mỗi giây (cân bằng giữa hiệu năng và an toàn)
```

| appendfsync | Mô tả | Rủi ro mất dữ liệu |
|-------------|--------|---------------------|
| `always` | Ghi mỗi command | Không mất, nhưng chậm |
| `everysec` | Ghi mỗi giây (mặc định) | Tối đa mất 1 giây dữ liệu |
| `no` | Để OS quyết định | Có thể mất vài giây |

---

## 6. Thực hành tổng hợp

Hãy thực hiện các bước sau trên redis-cli hoặc RedisInsight:

```redis
-- 1. Kết nối và xác thực
AUTH redis123

-- 2. Kiểm tra kết nối
PING

-- 3. Xem thông tin server
INFO server

-- 4. Tạo vài key
SET name "Redis Learner"
SET counter 0

-- 5. Kiểm tra số key
DBSIZE

-- 6. Tạo key với TTL (tự xóa sau 10 giây)
SET temp "tôi sẽ biến mất" EX 10

-- 7. Kiểm tra TTL còn lại
TTL temp

-- 8. Đợi 10 giây rồi thử lại
GET temp
-- Kết quả: (nil) — key đã bị xóa tự động

-- 9. Xem tất cả key còn lại
KEYS *

-- 10. Dọn dẹp
FLUSHDB
```

---

## 7. Tóm tắt bài học

| Khái niệm | Giải thích |
|------------|------------|
| Docker Compose | Dùng để chạy Redis + RedisInsight cùng lúc |
| redis-cli | Công cụ dòng lệnh để tương tác với Redis |
| RedisInsight | Giao diện UI chính thức, truy cập tại `localhost:5540` |
| AUTH | Xác thực password trước khi thao tác |
| AOF | Append-Only File — ghi log mỗi command để persistence |
| maxmemory-policy | Chính sách xóa key khi hết bộ nhớ |
| TTL | Time To Live — key tự xóa sau thời gian nhất định |
| SELECT | Chuyển đổi giữa 16 database (0-15) |

---

## 8. Câu hỏi ôn tập

1. Tại sao nên dùng Docker để học Redis thay vì cài trực tiếp?
2. `--appendonly yes` trong command Redis có tác dụng gì?
3. Sự khác biệt giữa `docker compose stop` và `docker compose down -v`?
4. Eviction policy `allkeys-lru` hoạt động như thế nào?
5. Tại sao không nên dùng `KEYS *` trong production?

---

## Câu hỏi phát sinh

> _(Phần này sẽ được cập nhật khi bạn có câu hỏi trong quá trình học)_

---

**Bài trước:** [Bài 01 - Giới thiệu Redis](../01-gioi-thieu-redis/bai-hoc.md)
**Bài tiếp theo:** [Bài 03 - Kiểu dữ liệu cơ bản](../03-kieu-du-lieu-co-ban/bai-hoc.md)
