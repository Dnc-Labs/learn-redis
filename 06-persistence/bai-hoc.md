# Bài 06: Persistence (RDB, AOF) — Lưu trữ dữ liệu bền vững

> **Trạng thái:** Hoàn thành

---

## Bài toán

Redis lưu mọi thứ trong RAM. Nếu Redis crash hoặc restart → **mất toàn bộ data**. Persistence là cơ chế ghi data từ RAM xuống **disk** để khi restart có thể load lại.

Redis có 2 cơ chế:
1. **RDB (Redis Database)** — Chụp "ảnh" toàn bộ data tại một thời điểm (snapshot)
2. **AOF (Append Only File)** — Ghi lại từng command thay đổi data

---

## 1. RDB — Snapshot

Tại thời điểm chụp, Redis lưu toàn bộ data thành 1 file `dump.rdb`. Khi restart, Redis đọc file này để khôi phục.

### Cấu hình tự động chụp

```
save 3600 1       -- Chụp nếu 3600 giây có ít nhất 1 key thay đổi
save 300 100      -- Chụp nếu 300 giây có ít nhất 100 key thay đổi
save 60 10000     -- Chụp nếu 60 giây có ít nhất 10000 key thay đổi
```

### Chụp thủ công

```redis
BGSAVE             -- Chụp ở background (không block)
SAVE               -- Chụp trên main thread (block Redis!)
```

### Nhược điểm

Nếu Redis chụp snapshot lúc 10:00, ghi thêm data từ 10:00 đến 10:05, lúc 10:05 crash → **mất toàn bộ 5 phút data** giữa 2 lần snapshot.

---

## 2. AOF — Append Only File

Thay vì chụp ảnh, AOF **ghi lại từng command** thay đổi data vào file:

```
SET user:1 "Avada"
INCR counter
LPUSH orders "order:1"
SET token "abc" EX 60
...
```

Khi restart, Redis **replay** lại toàn bộ command để khôi phục data.

### 3 chế độ ghi xuống disk (fsync)

| Chế độ | Cách hoạt động | Mất data tối đa | Hiệu năng |
|--------|---------------|-----------------|------------|
| **always** | Ghi disk **mỗi command** | Gần như **0** | **Chậm nhất** |
| **everysec** | Ghi disk **mỗi giây** | **~1 giây** | **Cân bằng** (phổ biến nhất) |
| **no** | Để OS tự quyết khi nào ghi | Tuỳ OS, có thể vài chục giây | Nhanh nhất |

`everysec` được dùng phổ biến nhất vì trong 1 giây có nhiều command sẽ được **gom lại** ghi 1 lần → cân bằng giữa an toàn và hiệu năng.

### AOF Rewrite — Giảm kích thước file

AOF ghi mọi command → file ngày càng lớn. Ví dụ:

```
SET counter 1
INCR counter        -- counter = 2
INCR counter        -- counter = 3
INCR counter        -- counter = 4
INCR counter        -- counter = 5
```

5 dòng nhưng chỉ cần `SET counter 5` là đủ. **AOF Rewrite** viết lại file gọn hơn, bỏ command thừa.

---

## 3. So sánh RDB vs AOF

| | RDB | AOF |
|--|-----|-----|
| **Cách lưu** | Snapshot toàn bộ data | Ghi từng command |
| **Mất data** | Giữa 2 lần snapshot (phút) | Tối đa ~1 giây (everysec) |
| **File size** | Nhỏ, nén tốt | Lớn hơn (có rewrite giảm bớt) |
| **Khôi phục** | Nhanh (load file binary) | Chậm hơn (replay từng command) |

**Khuyến nghị:** Dùng **cả hai** — AOF đảm bảo ít mất data, RDB để backup và khôi phục nhanh.

---

## 4. RDB + AOF Hybrid (từ Redis 4.0+)

Khi AOF rewrite, Redis ghi **phần đầu dạng RDB** (snapshot) + **phần đuôi dạng AOF** (command mới sau snapshot):

```
┌─────────────────────────────┐
│  RDB snapshot (binary)      │  ← load nhanh
│─────────────────────────────│
│  AOF commands sau snapshot  │  ← data mới nhất
└─────────────────────────────┘
```

Kết hợp ưu điểm: khôi phục **nhanh** + **ít mất data**.

```
aof-use-rdb-preamble yes    -- mặc định bật từ Redis 7
```

### Cấu hình mặc định

| Cơ chế | Mặc định |
|--------|----------|
| RDB | **Bật** |
| AOF | **Tắt** (phải tự bật `appendonly yes`) |
| Hybrid (aof-use-rdb-preamble) | **Bật** — nhưng chờ AOF bật mới có tác dụng |

Muốn dùng full combo:
```
appendonly yes
appendfsync everysec
```

---

## 5. Quá trình lưu trữ và khôi phục chi tiết

### Khi Redis đang chạy — data được lưu như nào?

```
Mỗi command ghi data (SET, INCR, LPUSH...)
    │
    ├─ Xử lý trong RAM (bình thường)
    │
    ├─ Ghi command vào AOF buffer → mỗi giây flush xuống disk (everysec)
    │
    └─ RDB snapshot định kỳ (khi đủ điều kiện save)
```

Trên disk lúc này có:
- `appendonly.aof` — chứa AOF (hybrid format: RDB snapshot + AOF commands mới)
- `dump.rdb` — snapshot gần nhất

### Khi Redis crash → bật lại — load data như nào?

```
Redis khởi động
    │
    ├─ Có AOF không?
    │   ├─ CÓ → Dùng AOF để khôi phục (đầy đủ hơn)
    │   │         ├─ Đọc phần RDB ở đầu file → load nhanh (bulk data)
    │   │         └─ Replay phần AOF commands ở cuối → data mới nhất
    │   │
    │   └─ KHÔNG → Dùng dump.rdb để khôi phục
    │
    └─ Không có gì → khởi động trống
```

**AOF được ưu tiên hơn RDB** khi khôi phục vì data đầy đủ hơn. Với hybrid, load AOF cũng nhanh vì phần lớn data ở dạng RDB binary, chỉ phần nhỏ cuối cần replay command.

---

## Câu hỏi phát sinh

### Q1: Từ Redis 7 thì hybrid được mặc định bật?

Đúng, `aof-use-rdb-preamble yes` mặc định bật từ Redis 7. Nhưng chỉ có tác dụng khi **AOF đang bật** (`appendonly yes`). Nếu không config AOF thì hybrid không có ý nghĩa.

### Q2: Chạy Redis qua Docker với config `--appendonly yes` thì đang dùng chế độ nào?

Với `redis:7-alpine` và `--appendonly yes`:
- **RDB** bật (mặc định)
- **AOF** bật (`--appendonly yes`)
- **Hybrid** tự động bật (Redis 7 mặc định)

→ Đang chạy **full combo**: RDB + AOF hybrid.

### Q3: Khi Redis crash rồi bật lại, data load lại như nào?

Redis ưu tiên **AOF** vì đầy đủ hơn. Với hybrid format: đọc phần RDB ở đầu file (load nhanh), rồi replay phần AOF commands ở cuối (data mới nhất). Nếu không có AOF thì dùng `dump.rdb`. Không có gì thì khởi động trống.

---

**Bài trước:** [Bài 05 - Key Management và Expiration](../05-key-management-expiration/bai-hoc.md)
**Bài tiếp theo:** [Bài 07 - Pub/Sub](../07-pub-sub/bai-hoc.md)
