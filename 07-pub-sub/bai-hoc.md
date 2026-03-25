# Bài 07: Pub/Sub — Hệ thống messaging

> **Trạng thái:** Hoàn thành

---

## Bài toán

Hệ thống e-commerce: khi user đặt hàng, cần gửi email, trừ tồn kho, ghi log analytics. Nếu order service gọi trực tiếp từng service → **coupling chặt**, thêm service mới phải sửa code order service.

**Pub/Sub** giải quyết: order service chỉ **publish** message lên channel, các service khác **subscribe** channel đó → ai cần thì tự nhận.

```
Order Service ──publish──▶ channel:orders
                                │
                    ┌───────────┼───────────┐
                    ▼           ▼           ▼
               Email Svc   Stock Svc   Analytics Svc
```

---

## 1. Các command cơ bản

### SUBSCRIBE / PUBLISH

```redis
-- Terminal 1 (subscriber): lắng nghe channel
SUBSCRIBE channel:orders

-- Terminal 2 (publisher): gửi message
PUBLISH channel:orders "order:1001 created"
```

Subscriber nhận được message ngay lập tức.

### PSUBSCRIBE — Subscribe theo pattern

```redis
PSUBSCRIBE channel:*
```

Nhận message từ **tất cả channel** bắt đầu bằng `channel:` — ví dụ `channel:orders`, `channel:payments`, `channel:notifications`...

---

## 2. Fire and Forget — Đặc điểm quan trọng nhất

Redis Pub/Sub **không lưu message**. Nếu subscriber offline → **mất message**. Khi subscribe lại cũng không nhận được message cũ.

| | Redis Pub/Sub | Message Queue (Kafka, RabbitMQ) |
|--|--------------|-------------------------------|
| Lưu message | **Không** | Có |
| Subscriber offline | **Mất message** | Nhận lại khi online |
| Tốc độ | Rất nhanh | Chậm hơn |

**Phù hợp cho:** realtime notification, chat, live update dashboard — những trường hợp mất message không nghiêm trọng.

**Cần đảm bảo không mất message** → dùng **Redis Stream** thay vì Pub/Sub.

---

## 3. PSUBSCRIBE — Lưu ý khi dùng

`PSUBSCRIBE` tiện lợi nhưng cần cẩn thận:

- **Quá tải:** Số lượng channel lớn → message lớn → service nhận quá nhiều message có thể crash
- **Khó maintain:** Service xử lý quá nhiều logic business từ nhiều channel khác nhau
- **Tốn CPU:** Redis phải match từng message với pattern, nhiều pattern → chậm hơn `SUBSCRIBE` channel cụ thể

**Thực tế:** Dùng `SUBSCRIBE` channel cụ thể khi biết rõ cần gì. Chỉ dùng `PSUBSCRIBE` khi thật sự cần lắng nghe nhóm channel có chung prefix.

---

## Câu hỏi phát sinh

### Q1: Subscriber tắt rồi bật lại có nhận được message cũ không?

**Không.** Redis Pub/Sub là Fire and Forget — message gửi xong là mất, không lưu lại. Subscriber offline thì mất message. Đây là khác biệt lớn nhất so với message queue (Kafka, RabbitMQ).

### Q2: PSUBSCRIBE tiện lợi nhưng có đánh đổi gì?

3 vấn đề chính:
1. **Quá tải** — nhận quá nhiều message từ nhiều channel, service có thể crash
2. **Khó maintain** — code phình to vì xử lý logic từ nhiều nguồn khác nhau
3. **Tốn CPU** — Redis phải match pattern cho từng message, chậm hơn subscribe trực tiếp

---

**Bài trước:** [Bài 06 - Persistence (RDB, AOF)](../06-persistence/bai-hoc.md)
**Bài tiếp theo:** [Bài 08 - Transaction và Lua Script](../08-transaction-va-lua-script/bai-hoc.md)
