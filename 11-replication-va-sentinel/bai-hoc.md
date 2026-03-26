# Bài 11: Replication và Sentinel — Tính sẵn sàng cao

> **Trạng thái:** Hoàn thành

---

## Bài toán

Chỉ chạy 1 Redis server → server crash → toàn bộ hệ thống không đọc/ghi cache được → app chết. Cần chạy nhiều server Redis và đồng bộ data giữa chúng.

---

## 1. Replication — Master / Replica

```
Client ghi/đọc → Master (server chính)
                    │
                    │ tự động đồng bộ data
                    │
              ┌─────┼─────┐
              ▼     ▼     ▼
          Replica1  Replica2  Replica3 ← Client đọc
```

- **Master** — nhận cả đọc + ghi
- **Replica** — chỉ **đọc** (readonly mặc định), nhận data từ Master tự động

### Lợi ích

- **Master crash** → vẫn còn Replica có data
- **Đọc nhiều** → chia tải đọc sang Replica, Master chỉ lo ghi

### Replica tự động readonly

Khi Replica connect tới Master bằng `replicaof`, Redis **tự động set readonly**. Có config `replica-read-only no` để tắt nhưng **không ai làm vậy** vì ghi vào Replica → data không đồng bộ ngược lên Master → data lệch.

---

## 2. Sentinel — Tự động failover

Replica **không tự lên làm Master** khi Master crash. Phải thủ công chuyển → chậm, rủi ro downtime. Sentinel giải quyết vấn đề này.

### Sentinel là gì?

Sentinel là **mode đặc biệt của Redis** — cùng image `redis:7-alpine`, chỉ khác lệnh khởi động:

```bash
redis-server ...              # Mode bình thường — lưu data
redis-sentinel sentinel.conf  # Mode giám sát — chỉ monitor, không lưu data
```

1 process Redis không thể chạy cả 2 mode cùng lúc → cần process riêng.

### Kiến trúc

```
Server 1: Master    + Sentinel 1
Server 2: Replica 1 + Sentinel 2
Server 3: Replica 2 + Sentinel 3
```

Mỗi server chạy 2 process: 1 Redis + 1 Sentinel. Sentinel phải nằm **khác máy** nhau.

### Tại sao cần nhiều Sentinel (thường 3)?

Nếu chỉ 1 Sentinel mà **mất mạng** → nghĩ Master chết → promote Replica → lúc này có **2 Master** → data split. Nhiều Sentinel **bỏ phiếu** (quorum) — đa số đồng ý Master chết mới failover.

### Quá trình failover

1. Sentinel detect Master không phản hồi (5 giây)
2. Các Sentinel **bỏ phiếu** xác nhận Master thật sự chết
3. Chọn 1 Replica → **promote lên Master mới**
4. Các Replica còn lại tự chuyển sang follow Master mới
5. Client được thông báo Master mới ở đâu

### Config Sentinel

```
port 26379
sentinel resolve-hostnames yes
sentinel announce-hostnames yes
sentinel monitor mymaster redis-master 6379 2
#                                           ^ quorum = 2 (cần 2/3 đồng ý)
sentinel auth-pass mymaster redis123
sentinel down-after-milliseconds mymaster 5000    -- 5 giây không phản hồi → coi như chết
sentinel failover-timeout mymaster 10000           -- timeout failover 10 giây
sentinel parallel-syncs mymaster 1
```

### Giao tiếp giữa các node

- **Replica** biết Master qua config `replicaof redis-master 6379`
- **Sentinel** biết Master qua config `sentinel monitor mymaster redis-master 6379 2`
- Sentinel tự **discover** các Replica và Sentinel khác thông qua Master
- Replica không cần biết nhau

Trong production, thay hostname bằng **IP thật** hoặc **DNS**.

---

## 3. Client connect qua Sentinel

Khi Master failover, IP thay đổi. Nếu connect trực tiếp → phải đổi code. Giải pháp: **connect qua Sentinel**:

```python
# ❌ Connect trực tiếp — Master chết phải đổi IP
redis = Redis(host="10.0.1.100", port=6379)

# ✅ Connect qua Sentinel — tự biết Master mới ở đâu
sentinel = Sentinel([
    ("sentinel-1", 26379),
    ("sentinel-2", 26379),
    ("sentinel-3", 26379),
])
redis = sentinel.master_for("mymaster", password="redis123")
redis.set("key", "value")   # Luôn ghi đúng Master, dù failover
```

Client hỏi Sentinel → Sentinel trả IP Master hiện tại → client connect. Master thay đổi → Sentinel thông báo → client tự chuyển. **Code không đổi**.

---

## 4. Triển khai thực tế

### Self-managed (tự quản lý)

Đặt trên cloud ở **khác Availability Zone** — mỗi AZ là 1 data center riêng:

```
AZ-1: EC2 instance → Master    + Sentinel 1
AZ-2: EC2 instance → Replica 1 + Sentinel 2
AZ-3: EC2 instance → Replica 2 + Sentinel 3
```

AZ-1 mất điện → AZ-2, AZ-3 vẫn sống → Sentinel failover → hệ thống vẫn chạy.

### Managed Redis (không cần tự config)

Các cloud provider có sẵn:
- AWS: **ElastiCache** / **MemoryDB**
- GCP: **Memorystore**
- Azure: **Azure Cache for Redis**

Chỉ cần chọn số Replica, bật Auto Failover → họ lo hết Replication, Sentinel, failover.

---

## 5. Thực hành — Docker Compose Lab

File `docker-compose.yml` và `sentinel.conf` trong thư mục này tạo môi trường:
- 1 Master (port 6380) + 2 Replica (port 6381, 6382) + 3 Sentinel (port 26379-26381)

### Test Replication

```bash
# Ghi vào Master
docker exec redis-master redis-cli -a redis123 SET test "hello from master"

# Đọc từ Replica → có data
docker exec redis-replica-1 redis-cli -a redis123 GET test

# Ghi vào Replica → READONLY error
docker exec redis-replica-1 redis-cli -a redis123 SET test2 "fail"
```

### Test Failover

```bash
# Kill Master
docker stop redis-master

# Đợi 5-10 giây, hỏi Sentinel Master mới là ai
docker exec sentinel-2 redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster

# Kiểm tra role
docker exec redis-replica-1 redis-cli -a redis123 INFO replication | grep role
# → role:master (đã được promote!)

# Data cũ vẫn còn
docker exec redis-replica-1 redis-cli -a redis123 GET test
# → "hello from master"

# Ghi vào Master mới → OK
docker exec redis-replica-1 redis-cli -a redis123 SET test2 "written to new master"
```

---

## Câu hỏi phát sinh

### Q1: Sentinel là phần mềm khác hay có sẵn trong Redis?

Có sẵn trong Redis — là mode đặc biệt của `redis-server`. Chạy bằng `redis-sentinel` hoặc `redis-server --sentinel`. Cùng image, khác command.

### Q2: Mỗi Redis server có 1 Sentinel hay 1 server có 3 Sentinel?

Mỗi server chạy **1 Sentinel**. 3 Sentinel nằm trên 3 server khác nhau. Dồn vào 1 server → server đó crash → mất hết → vô nghĩa.

### Q3: Deploy thực tế cần 6 server Redis?

Không. Chỉ cần **3 server vật lý**, mỗi server chạy 2 process (1 Redis + 1 Sentinel). Trong Docker tách thành 6 container cho rõ ràng.

### Q4: Sao Docker Compose không thấy chỉ ra địa chỉ để các server giao tiếp?

Có — Replica biết Master qua `--replicaof redis-master 6379`, Sentinel qua `sentinel monitor mymaster redis-master 6379 2`. Docker Compose tự resolve tên service thành IP. Production thay bằng IP thật hoặc DNS.

### Q5: Readonly của Replica là do Redis tự quyết định?

Đúng. Khi `replicaof` connect tới Master, Redis **tự động set readonly**. Có config tắt nhưng không ai làm vì ghi vào Replica → data lệch.

### Q6: Managed Redis thì không cần config Replication/Sentinel?

Đúng. Chỉ chọn số Replica, bật Auto Failover → cloud provider lo hết. Nhưng hiểu cách hoạt động vẫn quan trọng để debug khi có sự cố.

### Q7: Master down, Replica lên thay thì phải thay đổi code vì IP khác?

Không. Connect qua **Sentinel** thay vì trực tiếp. Client hỏi Sentinel → Sentinel trả IP Master hiện tại. Master thay đổi → Sentinel thông báo → client tự chuyển. Code không đổi.

---

**Bài trước:** [Bài 10 - Redis trong thực tế](../10-redis-trong-thuc-te/bai-hoc.md)
**Bài tiếp theo:** [Bài 12 - Redis Cluster](../12-redis-cluster/bai-hoc.md)
