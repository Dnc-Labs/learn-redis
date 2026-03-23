# Bài 04: Kiểu Dữ Liệu Nâng Cao

> **Trạng thái:** Hoàn thành

---

## 1. HyperLogLog — Đếm số lượng phần tử unique

### Bài toán

Đếm số lượng IP unique truy cập website. Dùng Set thì 10 triệu IP tốn ~400MB RAM. HyperLogLog chỉ tốn **~12KB** với sai số ≤ 0.81%.

| | Set | HyperLogLog |
|--|-----|-------------|
| 10 triệu phần tử | ~400MB RAM | **~12KB** RAM |
| Kết quả | Chính xác 100% | Sai số ≤ **0.81%** |
| Xem lại phần tử | Được (`SMEMBERS`) | **Không được** — chỉ đếm, không lưu |

### Cách hoạt động

HyperLogLog **không lưu từng phần tử**. Khi thêm phần tử:

1. **Hash** giá trị thành chuỗi 64 bit
2. Đếm số **leading zeros** (bit 0 liên tiếp ở đầu)
3. Ghi nhận **giá trị max leading zeros** từng gặp

Ý tưởng toán học: Giống tung đồng xu — nếu thấy "5 mặt sấp liên tiếp", suy luận đã tung khoảng 2^5 = 32 lần. Càng nhiều leading zeros → càng nhiều phần tử unique.

**Check duplicate:** Cùng input → cùng hash → cùng leading zeros → giá trị max không đổi → kết quả đếm không tăng. Không cần lưu phần tử gốc.

**Sai số 0.81%:** Redis dùng 16,384 register, mỗi register theo dõi leading zeros riêng, rồi lấy trung bình điều hòa (harmonic mean):

```
Sai số = 1.04 / √m
       = 1.04 / √16384
       = 1.04 / 128
       ≈ 0.81%
```

### Các command

Prefix **PF** = **P**hilippe **F**lajolet (nhà toán học phát minh thuật toán):

```redis
-- Thêm phần tử
PFADD visitors "1.2.3.4"
PFADD visitors "5.6.7.8"
PFADD visitors "1.2.3.4"      -- trùng, bỏ qua

-- Đếm số lượng unique (xấp xỉ)
PFCOUNT visitors               → 2

-- Gộp nhiều HLL lại (ví dụ: gộp nhiều ngày)
PFMERGE visitors:week visitors:mon visitors:tue visitors:wed
PFCOUNT visitors:week          → tổng unique cả tuần
```

| Command | Gốc | Nghĩa |
|---------|------|--------|
| **PFADD** | PF + Add | Thêm phần tử |
| **PFCOUNT** | PF + Count | Đếm số unique |
| **PFMERGE** | PF + Merge | Gộp nhiều HLL |

### Khi nào dùng?

- Cần đếm **số lượng** unique, **không cần biết** cụ thể từng phần tử
- Dữ liệu lớn (hàng triệu/tỷ phần tử), cần tiết kiệm RAM
- Chấp nhận sai số nhỏ (~0.81%)
- Ví dụ: unique visitors, unique search keywords, unique products viewed

---

## 2. Bitmap — Thao tác trên từng bit

### Bitmap là gì?

Bitmap không phải kiểu dữ liệu riêng — bản chất vẫn là **String**, nhưng Redis cung cấp command để thao tác trên **từng bit** (0 hoặc 1).

```
Key: "user:login"

Bit position:  0  1  2  3  4  5  6  7  8  9  ...
Value:         1  0  1  1  0  0  1  0  1  1  ...
```

Mỗi bit chỉ tốn **1 bit bộ nhớ** — 1 triệu user chỉ tốn ~**125KB** (1,000,000 ÷ 8 bytes).

### Ví dụ: Điểm danh đăng nhập

Dùng **user ID làm bit position**:

```redis
-- User 0 đăng nhập
SETBIT login:2026-03-23 0 1

-- User 5 đăng nhập
SETBIT login:2026-03-23 5 1

-- User 100 đăng nhập
SETBIT login:2026-03-23 100 1

-- Kiểm tra user 5 có đăng nhập không?
GETBIT login:2026-03-23 5      → 1 (có)

-- Kiểm tra user 3?
GETBIT login:2026-03-23 3      → 0 (không)

-- Đếm tổng bao nhiêu user đăng nhập?
BITCOUNT login:2026-03-23      → 3
```

### Phép toán bitwise

```redis
-- login:mon = user 0,1,3 đã login    → 1 1 0 1
-- login:tue = user 0,2,3 đã login    → 1 0 1 1

-- AND: user đăng nhập CẢ 2 ngày
BITOP AND login:both login:mon login:tue
-- Kết quả: 1 0 0 1 → user 0 và 3

-- OR: user đăng nhập ÍT NHẤT 1 ngày
BITOP OR login:any login:mon login:tue
-- Kết quả: 1 1 1 1 → user 0, 1, 2, 3

BITCOUNT login:both         → 2
BITCOUNT login:any          → 4
```

### Các command

| Command | Gốc | Nghĩa |
|---------|------|--------|
| **SETBIT** | Set Bit | Gán giá trị bit |
| **GETBIT** | Get Bit | Đọc giá trị bit |
| **BITCOUNT** | Bit Count | Đếm số bit = 1 |
| **BITOP** | Bit Operation | Phép toán AND/OR/XOR/NOT giữa nhiều key |

### Khi nào dùng?

- Dữ liệu là trạng thái **có/không** (boolean)
- ID là **số nguyên liên tục** (dùng làm bit position)
- Số lượng lớn, cần tiết kiệm RAM
- Ví dụ: điểm danh, feature flag, login streak (`BITOP AND` nhiều ngày)

---

## 3. Geospatial — Dữ liệu tọa độ địa lý

### Geospatial là gì?

Lưu **tọa độ** (longitude, latitude), tính **khoảng cách** hoặc tìm **điểm lân cận** trong bán kính.

Bản chất bên dưới dùng **Sorted Set** — Redis encode tọa độ thành score bằng thuật toán **Geohash**.

### Ví dụ: Tìm quán cà phê gần tôi

```redis
-- Thêm vị trí (GEOADD key longitude latitude member)
GEOADD cafes 105.8342 21.0278 "Highland"
GEOADD cafes 105.8529 21.0285 "Starbucks"
GEOADD cafes 105.8190 21.0245 "Phuc Long"

-- Xem tọa độ
GEOPOS cafes "Highland"
→ 105.8342, 21.0278

-- Tính khoảng cách giữa 2 điểm
GEODIST cafes "Highland" "Starbucks" km
→ 1.96 (km)

-- Tìm quán trong bán kính 2km từ tọa độ
GEOSEARCH cafes FROMLONLAT 105.83 21.03 BYRADIUS 2 km ASC
→ "Highland", "Phuc Long"

-- Tìm quán trong bán kính 2km từ 1 member có sẵn
GEOSEARCH cafes FROMMEMBER "Highland" BYRADIUS 2 km WITHCOORD WITHDIST ASC
→ "Highland" 0.0000 km
  "Phuc Long" 1.62 km
```

### Các command

Prefix **GEO** = **Geo**spatial:

```redis
-- Thêm tọa độ
GEOADD key longitude latitude member [longitude latitude member ...]

-- Xem tọa độ
GEOPOS key member

-- Tính khoảng cách (đơn vị: m, km, mi, ft)
GEODIST key member1 member2 [unit]

-- Tìm kiếm theo bán kính hoặc hình chữ nhật
GEOSEARCH key FROMLONLAT lon lat BYRADIUS radius unit [ASC|DESC] [COUNT n]
GEOSEARCH key FROMMEMBER member BYRADIUS radius unit [ASC|DESC] [COUNT n]
GEOSEARCH key FROMLONLAT lon lat BYBOX width height unit [ASC|DESC]
```

| Command | Gốc | Nghĩa |
|---------|------|--------|
| **GEOADD** | Geo + Add | Thêm tọa độ |
| **GEOPOS** | Geo + Position | Xem tọa độ |
| **GEODIST** | Geo + Distance | Tính khoảng cách |
| **GEOSEARCH** | Geo + Search | Tìm điểm lân cận |

### Lưu ý

Vì bản chất là Sorted Set, có thể dùng command của Sorted Set:

```redis
ZRANGE cafes 0 -1       -- Xem tất cả member
ZREM cafes "Phuc Long"  -- Xóa member
ZCARD cafes              -- Đếm số member
```

### Ứng dụng thực tế

- **Tìm cửa hàng/nhà hàng gần nhất**: Grab, ShopeeFood, Google Maps
- **Tìm tài xế gần nhất**: Cập nhật tọa độ tài xế liên tục bằng `GEOADD`, tìm bằng `GEOSEARCH`
- **Gợi ý bạn bè gần đây**: Tìm user trong bán kính X km

---

## 4. Stream — Hệ thống message nâng cao

### Tại sao cần Stream khi đã có List?

| | List | Stream |
|--|------|--------|
| Khi `RPOP` | Message **bị xóa** khỏi list | Message **vẫn còn**, nhiều consumer đọc lại được |
| Nhiều consumer | Mỗi message chỉ 1 consumer nhận | Hỗ trợ **Consumer Group** — chia message cho nhóm |
| Tracking | Không biết ai đã xử lý message nào | Redis tự track message nào đã được **acknowledge** |
| Message ID | Không có | Mỗi message có **ID tự động** theo timestamp |

**List** giống hàng đợi 1 người nhận, **Stream** giống hệ thống message chuyên nghiệp như **Kafka** hay **RabbitMQ** (nhưng nhẹ hơn).

### Các command cơ bản

Prefix **X** = Stream (vì các chữ cái khác đã hết):

```redis
-- Thêm message vào stream (* = Redis tự tạo ID)
XADD orders * user_id "1" product "Laptop" amount "1"
→ "1711180800000-0"    (ID = timestamp-sequence)

XADD orders * user_id "2" product "Phone" amount "2"
→ "1711180800001-0"

-- Đếm số message
XLEN orders                → 2

-- Đọc tất cả message (từ đầu đến cuối)
XRANGE orders - +
→ 1) "1711180800000-0"
      "user_id" "1" "product" "Laptop" "amount" "1"
   2) "1711180800001-0"
      "user_id" "2" "product" "Phone" "amount" "2"

-- Đọc N message mới nhất
XREVRANGE orders + - COUNT 1

-- Xóa message theo ID
XDEL orders "1711180800000-0"
```

### Consumer Group — Chia message cho nhóm xử lý

```
                         ┌─── Consumer A (xử lý order 1, 3, 5...)
Stream "orders" ────────►│
                         └─── Consumer B (xử lý order 2, 4, 6...)

                         Redis tự chia đều, không ai nhận trùng!
```

```redis
-- Tạo consumer group, đọc từ message mới nhất ($ = cuối stream)
XGROUP CREATE orders order-processors $ MKSTREAM

-- Consumer A đọc 1 message chưa ai xử lý
XREADGROUP GROUP order-processors consumerA COUNT 1 STREAMS orders >

-- Consumer B đọc 1 message tiếp theo (không trùng với A!)
XREADGROUP GROUP order-processors consumerB COUNT 1 STREAMS orders >

-- Consumer A xử lý xong, báo acknowledge
XACK orders order-processors "1711180800000-0"
```

| Command | Gốc | Nghĩa |
|---------|------|--------|
| **XADD** | X + Add | Thêm message |
| **XLEN** | X + Length | Đếm message |
| **XRANGE** | X + Range | Đọc theo khoảng |
| **XREVRANGE** | X + Reverse Range | Đọc ngược |
| **XDEL** | X + Delete | Xóa message |
| **XGROUP CREATE** | X + Group Create | Tạo consumer group |
| **XREADGROUP** | X + Read Group | Đọc message theo group |
| **XACK** | X + Acknowledge | Xác nhận đã xử lý xong |

### Ứng dụng thực tế

- **Event sourcing**: Lưu mọi sự kiện (đặt hàng, thanh toán, giao hàng) theo thứ tự
- **Real-time log processing**: Nhiều worker cùng xử lý log song song
- **Chat / notification**: Lưu lịch sử tin nhắn, user mới vào đọc lại được
- **Microservices communication**: Service A gửi event, Service B & C subscribe

---

## Tóm tắt 4 kiểu dữ liệu nâng cao

| Kiểu | Prefix | Bản chất | Ứng dụng chính |
|------|--------|----------|----------------|
| **HyperLogLog** | PF | Thuật toán xấp xỉ | Đếm unique với RAM cực thấp (~12KB) |
| **Bitmap** | _(không có)_ | String thao tác trên bit | Trạng thái có/không cho số lượng lớn |
| **Geospatial** | GEO | Sorted Set + Geohash | Tìm kiếm theo vị trí địa lý |
| **Stream** | X | Log có thứ tự | Message queue nâng cao, event sourcing |

---

## Câu hỏi phát sinh

### Q1: HyperLogLog không lưu phần tử thì dựa vào đâu để check duplicate? Và con số 0.81% đến từ đâu?

**Check duplicate:** HyperLogLog không check duplicate theo nghĩa chính xác. Khi thêm phần tử, Redis hash giá trị thành chuỗi 64 bit, rồi đếm leading zeros. Vì hash là **deterministic** (cùng input → cùng output), phần tử trùng sẽ tạo ra cùng hash → cùng leading zeros → giá trị max không đổi → kết quả đếm không tăng. Không cần lưu phần tử gốc.

**Sai số 0.81%:** Redis dùng 16,384 register, mỗi register theo dõi leading zeros riêng, rồi lấy trung bình điều hòa (harmonic mean):

```
Sai số = 1.04 / √m
       = 1.04 / √16384
       = 1.04 / 128
       ≈ 0.81%
```

Muốn chính xác hơn → tăng số register → tốn nhiều RAM hơn. Redis chọn 16,384 là điểm cân bằng tốt giữa độ chính xác và bộ nhớ (~12KB).

---

**Bài trước:** [Bài 03 - Kiểu dữ liệu cơ bản](../03-kieu-du-lieu-co-ban/bai-hoc.md)
**Bài tiếp theo:** [Bài 05 - Key management và Expiration](../05-key-management-expiration/bai-hoc.md)
