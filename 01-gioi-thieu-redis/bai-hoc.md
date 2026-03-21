# Bài 01: Giới Thiệu Redis

---

## 1. Redis là gì?

**Redis** (viết tắt của **RE**mote **DI**ctionary **S**erver) là một hệ thống lưu trữ dữ liệu dạng **key-value** trong bộ nhớ (**in-memory**), mã nguồn mở, được sử dụng rộng rãi như:

- **Database** (cơ sở dữ liệu)
- **Cache** (bộ nhớ đệm)
- **Message Broker** (trung gian truyền thông điệp)
- **Streaming Engine** (công cụ xử lý luồng dữ liệu)

Redis được viết bằng ngôn ngữ **C**, được tạo ra bởi **Salvatore Sanfilippo** vào năm 2009.

---

## 2. Tại sao cần Redis?

### 2.1. Vấn đề với database truyền thống

Hãy tưởng tượng bạn có một ứng dụng web:

```
Người dùng → Server → Database (MySQL/PostgreSQL)
```

Mỗi lần người dùng truy vấn, server phải đọc dữ liệu từ **disk** (ổ cứng). Với lượng người dùng lớn, database trở thành **bottleneck** (nút thắt cổ chai) vì:

- Đọc/ghi từ disk **chậm** (đơn vị mili giây - milliseconds)
- Số lượng **connection** có giới hạn
- Các **query** phức tạp tốn nhiều thời gian xử lý

### 2.2. Redis giải quyết như thế nào?

Redis lưu trữ dữ liệu trong **RAM** (bộ nhớ), nên tốc độ đọc/ghi cực nhanh:

| Thao tác | Disk (HDD/SSD) | RAM (Redis) |
|----------|----------------|-------------|
| Đọc dữ liệu | ~1-10 ms | ~0.1-0.5 ms |
| Throughput | ~1,000-10,000 ops/s | ~100,000+ ops/s |

> **Ví dụ thực tế:** Một trang thương mại điện tử có 10,000 người dùng cùng xem trang chủ. Thay vì mỗi lần đều query database để lấy danh sách sản phẩm hot, ta lưu kết quả vào Redis. 10,000 request chỉ cần 1 lần query database, 9,999 lần còn lại đọc từ Redis.

---

## 3. Đặc điểm nổi bật của Redis

### 3.1. In-Memory nhưng vẫn Persistent
- Dữ liệu nằm trong RAM → **nhanh**
- Hỗ trợ **RDB** (snapshot) và **AOF** (append-only file) để lưu dữ liệu xuống disk → **không mất dữ liệu** khi restart

### 3.2. Đa dạng kiểu dữ liệu
Không chỉ là key-value đơn giản, Redis hỗ trợ nhiều **data structure** phong phú:

| Kiểu dữ liệu | Mô tả | Ví dụ sử dụng |
|---------------|--------|----------------|
| **String** | Chuỗi, số, binary | Cache, counter, session |
| **List** | Danh sách có thứ tự | Message queue, timeline |
| **Set** | Tập hợp không trùng lặp | Tag, unique visitor |
| **Hash** | Bảng băm (field-value) | Object, user profile |
| **Sorted Set** | Tập hợp có điểm số | Leaderboard, ranking |
| **HyperLogLog** | Đếm phần tử duy nhất (xấp xỉ) | Unique visitor count |
| **Bitmap** | Thao tác trên bit | Feature flag, online status |
| **Stream** | Log có cấu trúc | Event sourcing |
| **Geospatial** | Tọa độ địa lý | Tìm kiếm gần đây |

### 3.3. Single-Threaded nhưng vẫn nhanh
Redis sử dụng **single-threaded** model với **I/O multiplexing** (epoll/kqueue):
- Không cần lo về **race condition** hay **deadlock**
- Mỗi command được thực thi **atomic** (nguyên tử)
- Tận dụng tối đa CPU nhờ tránh **context switching**

> **Lưu ý:** Từ Redis 6.0, Redis hỗ trợ **multi-threaded I/O** cho việc đọc/ghi network, nhưng việc xử lý command vẫn là single-threaded.

### 3.4. Tính năng khác
- **Replication**: Sao chép dữ liệu master → replica
- **Sentinel**: Tự động chuyển đổi dự phòng (failover)
- **Cluster**: Phân tán dữ liệu trên nhiều node
- **Pub/Sub**: Gửi/nhận thông điệp theo mô hình publish-subscribe
- **TTL** (Time To Live): Tự động xóa key sau thời gian nhất định
- **Lua Scripting**: Chạy script trên server

---

## 4. Khi nào nên dùng Redis?

### ✅ Nên dùng Redis khi:
- **Caching**: Giảm tải cho database chính
- **Session Management**: Lưu trữ session người dùng
- **Rate Limiting**: Giới hạn số request
- **Real-time Leaderboard**: Bảng xếp hạng thời gian thực
- **Message Queue**: Hàng đợi thông điệp đơn giản
- **Real-time Analytics**: Thống kê thời gian thực
- **Geospatial**: Tìm kiếm theo vị trí

### ❌ Không nên dùng Redis khi:
- Dữ liệu quá lớn so với RAM (Redis lưu mọi thứ trong RAM)
- Cần **query** phức tạp (JOIN, GROUP BY, subquery)
- Dữ liệu quan hệ phức tạp cần **ACID** đầy đủ
- Dữ liệu ít truy cập, không cần tốc độ cao

---

## 5. So sánh Redis với các công nghệ tương tự

| Tiêu chí | Redis | Memcached | MongoDB |
|----------|-------|-----------|---------|
| Kiểu lưu trữ | In-memory | In-memory | Disk (có cache) |
| Data structure | Phong phú | Chỉ String | Document (JSON) |
| Persistence | Có (RDB/AOF) | Không | Có |
| Cluster | Có | Không chính thức | Có |
| Pub/Sub | Có | Không | Có (Change Stream) |
| Use case chính | Cache, real-time | Cache đơn giản | Database chính |

---

## 6. Kiến trúc tổng quan

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Client 1   │     │   Client 2   │     │   Client N   │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       └────────────────────┼────────────────────┘
                            │
                    ┌───────▼───────┐
                    │  Redis Server │
                    │  (in-memory)  │
                    │               │
                    │  ┌─────────┐  │
                    │  │ Dataset │  │  ◄── Dữ liệu trong RAM
                    │  └─────────┘  │
                    │       │       │
                    │  ┌────▼────┐  │
                    │  │  Disk   │  │  ◄── Persistence (RDB/AOF)
                    │  └─────────┘  │
                    └───────────────┘
```

- **Client** giao tiếp với Redis qua giao thức **RESP** (Redis Serialization Protocol) trên **TCP**, mặc định port **6379**
- Dữ liệu được lưu trong RAM, tùy cấu hình sẽ được ghi xuống disk

---

## 7. Tóm tắt bài học

| Khái niệm | Giải thích |
|------------|------------|
| Redis | Hệ thống key-value in-memory, mã nguồn mở |
| In-memory | Lưu trữ trong RAM → nhanh |
| Persistence | RDB/AOF giúp dữ liệu không mất khi restart |
| Single-threaded | Xử lý command tuần tự, tránh race condition |
| Data structure | Hỗ trợ đa dạng: String, List, Set, Hash, Sorted Set... |
| Port mặc định | 6379 |

---

## 8. Câu hỏi ôn tập

### Câu 1: Redis viết tắt của cụm từ gì?

**REmote DIctionary Server** — máy chủ từ điển từ xa. Tên này phản ánh đúng bản chất: Redis hoạt động như một cuốn từ điển (dictionary / hash map) mà client truy cập từ xa qua mạng.

---

### Câu 2: Tại sao Redis nhanh hơn database truyền thống?

Có 3 lý do chính:

1. **In-memory**: Dữ liệu nằm hoàn toàn trong RAM. Truy cập RAM nhanh gấp **hàng chục đến hàng trăm lần** so với đọc từ disk (SSD/HDD).
2. **Data structure tối ưu**: Redis sử dụng các cấu trúc dữ liệu được thiết kế riêng (hash table, skip list, ziplist...) thay vì B-tree index như database truyền thống.
3. **Không có overhead của SQL**: Không cần parse query, không cần query optimizer, không cần JOIN nhiều bảng. Mỗi command đi thẳng đến dữ liệu.

> **Ví dụ so sánh:**
> - MySQL: `SELECT name FROM users WHERE id = 1` → parse SQL → query plan → tìm index trên disk → đọc data → trả về (~1-5ms)
> - Redis: `GET user:1:name` → tra hash table trong RAM → trả về (~0.1ms)

---

### Câu 3: Redis dùng single-threaded, vậy tại sao vẫn xử lý được hàng trăm nghìn request/giây?

Nhiều người lầm tưởng single-threaded = chậm. Thực tế Redis nhanh vì:

1. **I/O Multiplexing** (epoll/kqueue): Redis dùng **event loop** để xử lý hàng nghìn connection cùng lúc trên một thread duy nhất, tương tự cách **Node.js** hoạt động. Thay vì tạo thread cho mỗi connection, Redis đăng ký tất cả socket vào kernel và được thông báo khi có dữ liệu sẵn sàng.

2. **Thao tác trong RAM cực nhanh**: Mỗi command chỉ mất **vài micro giây** (µs) để thực thi, nên single thread vẫn xử lý được rất nhiều command trong 1 giây.

3. **Không có context switching**: Multi-threaded phải tốn chi phí chuyển đổi giữa các thread (context switch), lock/unlock mutex. Single-threaded không tốn chi phí này.

4. **Bottleneck nằm ở network, không phải CPU**: Trong thực tế, giới hạn tốc độ Redis thường là băng thông mạng chứ không phải CPU.

```
                    ┌─── Client A (sẵn sàng đọc)
                    │
Event Loop ────────►├─── Client B (đang chờ)
(single thread)     │
                    └─── Client C (sẵn sàng ghi)

→ Redis xử lý A xong (vài µs) → xử lý C (vài µs) → quay lại check B
```

---

### Câu 4: Kể 3 trường hợp nên dùng Redis và 2 trường hợp không nên dùng

**✅ 3 trường hợp NÊN dùng:**

1. **Caching**: Lưu kết quả query database hoặc response API để giảm tải. Ví dụ: cache danh sách sản phẩm hot trên trang chủ, mỗi 5 phút refresh lại.
2. **Session Management**: Lưu session người dùng. Khi hệ thống có nhiều server (load balancer), session trong Redis giúp user không bị logout khi request đến server khác.
3. **Rate Limiting**: Giới hạn số lần gọi API. Ví dụ: mỗi user chỉ được gọi 100 request/phút. Dùng Redis INCR + EXPIRE để đếm và tự động reset.

**❌ 2 trường hợp KHÔNG NÊN dùng:**

1. **Dữ liệu lớn hơn RAM**: Nếu dataset là 100GB mà server chỉ có 32GB RAM → không phù hợp. Redis bắt buộc toàn bộ dữ liệu phải nằm trong RAM.
2. **Cần query phức tạp**: Nếu cần JOIN 5 bảng, GROUP BY, aggregate phức tạp → dùng database quan hệ (PostgreSQL, MySQL). Redis không hỗ trợ kiểu query này.

---

### Câu 5: Sự khác biệt chính giữa Redis và Memcached là gì?

| Tiêu chí | Redis | Memcached |
|----------|-------|-----------|
| **Data structure** | Phong phú (String, List, Set, Hash, Sorted Set...) | Chỉ có String |
| **Persistence** | Có (RDB, AOF) — dữ liệu sống sót qua restart | Không — mất sạch khi restart |
| **Pub/Sub** | Có | Không |
| **Lua Scripting** | Có | Không |
| **Replication** | Có (master-replica) | Không chính thức |
| **Max value size** | 512MB | 1MB |
| **Multi-thread** | Single-threaded (I/O multi-thread từ v6.0) | Multi-threaded |

**Tóm lại:** Memcached phù hợp khi chỉ cần cache key-value đơn giản, nhẹ và nhanh. Redis phù hợp khi cần nhiều tính năng hơn: data structure đa dạng, persistence, pub/sub, scripting.

> **Thực tế:** Phần lớn dự án hiện nay chọn Redis vì tính linh hoạt cao hơn nhiều so với Memcached, trong khi hiệu năng không thua kém đáng kể.

---

## Câu hỏi phát sinh

> _(Phần này sẽ được cập nhật khi bạn có câu hỏi trong quá trình học)_

---

**Bài tiếp theo:** [Bài 02 - Cài đặt và cấu hình Redis](../02-cai-dat-va-cau-hinh/bai-hoc.md)
