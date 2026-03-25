# Bài 09: Cache Strategies — Chiến lược caching

> **Trạng thái:** Hoàn thành

---

## Bài toán

App query database mỗi request → chậm, DB quá tải. Dùng Redis làm cache — nhưng **khi nào đọc cache, khi nào đọc DB, khi nào update cache?**

---

## 1. Cache-Aside (Lazy Loading) — Phổ biến nhất

```
Client request → Check Redis
                    │
            ┌───────┴───────┐
          CÓ cache        KHÔNG có cache
            │                 │
        Trả về ngay      Query DB → Lưu vào Redis → Trả về
```

```python
user = redis.get("user:123")
if user is None:                    # Cache miss
    user = db.query("SELECT * FROM users WHERE id = 123")
    redis.set("user:123", user, ex=300)   # Cache 5 phút
return user
```

### Khi data thay đổi trong DB

**Xóa cache** (phổ biến hơn — đơn giản, ít bug, lần đọc tiếp tự build cache mới):
```python
db.update("UPDATE users SET name = 'New' WHERE id = 123")
redis.delete("user:123")
```

**Update cache** (chỉ dùng khi data đơn giản VÀ cache miss tốn kém):
```python
db.update("UPDATE users SET name = 'New' WHERE id = 123")
redis.set("user:123", new_user, ex=300)
```

---

## 2. Write-Through — Ghi DB + cache cùng lúc

DB có gì, cache có đó. Thêm → ghi cả 2. Sửa → ghi cả 2. Xóa → xóa cả 2.

```java
// GHI: luôn ghi cả 2 nơi
void updateProduct(Product product) {
    db.save(product);                                    // Ghi DB
    redis.set("product:" + product.id, product, 300);   // Ghi cache
}

// ĐỌC: luôn có trong cache (vì ghi đã đảm bảo)
Product getProduct(String id) {
    Product product = redis.get("product:" + id);
    if (product == null) {
        // Chỉ miss khi cache hết TTL hoặc bị evict
        product = db.findById(id);
        redis.set("product:" + id, product, 300);
    }
    return product;
}

// XÓA: xóa cả 2 nơi
void deleteProduct(String id) {
    db.delete(id);
    redis.delete("product:" + id);
}
```

Cache **luôn đồng bộ** với DB, không bao giờ stale. Đánh đổi: **mọi lần ghi đều chậm hơn** vì phải ghi cả 2 nơi.

---

## 3. Write-Behind (Write-Back) — Ghi cache trước, DB sau

```java
// GHI: chỉ ghi Redis, trả về ngay
void updateProduct(Product product) {
    redis.set("product:" + product.id, product);
    redis.lpush("sync:queue", product.id);   // Đẩy vào queue để sync sau
}

// BACKGROUND JOB: chạy riêng, định kỳ sync xuống DB
void syncJob() {
    while (true) {
        String productId = redis.rpop("sync:queue");
        if (productId != null) {
            Product product = redis.get("product:" + productId);
            db.save(product);   // Ghi DB sau
        }
    }
}

// ĐỌC: luôn đọc Redis
Product getProduct(String id) {
    return redis.get("product:" + id);
}
```

Ghi **cực nhanh** vì chỉ ghi Redis. Đánh đổi: nếu Redis crash trước khi sync xuống DB → **mất data**.

---

## 4. So sánh và cách chọn

| | Cache-Aside | Write-Through | Write-Behind |
|--|------------|---------------|-------------|
| Đọc miss lần đầu | Chậm (query DB) | **Không miss** — cache luôn có | **Không miss** |
| Tốc độ ghi | Nhanh (chỉ ghi DB) | **Chậm** (ghi cả 2) | **Rất nhanh** (chỉ ghi cache) |
| Data consistency | Có thể stale | **Luôn đồng bộ** | Có thể mất nếu crash |
| Độ phức tạp | Đơn giản | Trung bình | Phức tạp |

| Trường hợp | Chiến lược |
|-----------|-----------|
| **Đọc nhiều, ghi ít** (xem sản phẩm, profile) | **Cache-Aside** |
| **Cần data luôn đồng bộ** (tồn kho, giá tiền) | **Write-Through** |
| **Ghi cực nhiều, chấp nhận rủi ro** (analytics, log) | **Write-Behind** |

---

## 5. Cache Stampede (Thunder Herd)

Chỉ xảy ra với **Cache-Aside** vì cache được build khi có request đọc (lazy loading). Write-Through và Write-Behind cache luôn có sẵn nên không bị.

**Vấn đề:** Key cache phổ biến hết TTL → hàng nghìn request cùng miss → cùng query DB → DB sập.

### Giải pháp 1: Random TTL — Tránh nhiều key hết hạn cùng lúc

```java
int ttl = 300 + random.nextInt(60);   // 300-360 giây
redis.set("product:" + id, product, ttl);
```

### Giải pháp 2: Locking — Cho 1 key hot, chỉ 1 request query DB

```java
Product getProduct(String id) {
    Product product = redis.get("product:" + id);
    if (product != null) return product;

    // Cache miss → thử lock
    boolean locked = redis.set("lock:product:" + id, "1", "NX", "EX", 5);

    if (locked) {
        // Mình được lock → query DB, set cache
        product = db.findById(id);
        redis.set("product:" + id, product, 300);
        redis.delete("lock:product:" + id);
    } else {
        // Người khác đang query → đợi chút rồi đọc cache lại
        Thread.sleep(50);
        product = redis.get("product:" + id);
    }
    return product;
}
```

1000 request miss → chỉ 1 query DB → DB an toàn.

---

## Câu hỏi phát sinh

### Q1: Khi data trong DB thay đổi, nên xóa cache hay update cache?

**Xóa cache phổ biến hơn** — đơn giản, ít bug. Data phức tạp, nhiều field thay đổi thì xóa cho đỡ xử lý logic. Update cache chỉ dùng khi data đơn giản VÀ cache miss tốn kém (query DB nặng).

### Q2: E-commerce đọc nhiều ghi ít nên dùng chiến lược nào?

**Cache-Aside** — đơn giản, chỉ cache data thực sự được đọc (không lãng phí RAM), ghi ít nên stale data không phải vấn đề lớn.

### Q3: Cache Stampede chỉ xảy ra với Cache-Aside?

Đúng. Cache-Aside build cache khi có request đọc (lazy loading) → cache miss → query DB. Write-Through và Write-Behind cache được build khi ghi → cache luôn có sẵn → không bị stampede.

---

**Bài trước:** [Bài 08 - Transaction và Lua Script](../08-transaction-va-lua-script/bai-hoc.md)
**Bài tiếp theo:** [Bài 10 - Redis trong thực tế](../10-redis-trong-thuc-te/bai-hoc.md)
