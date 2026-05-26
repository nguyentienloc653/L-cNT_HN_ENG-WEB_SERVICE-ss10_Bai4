# Phân tích: Dev vs Production Logging Configuration

## 1. Môi trường Dev

- Mục đích: hỗ trợ debug nhanh trong quá trình phát triển
- Output: Console (stdout)
- Level: DEBUG (hiển thị chi tiết luồng xử lý)
- Không cần lưu file vì:
    - không yêu cầu persistence
    - log chỉ phục vụ lập trình viên

👉 Ưu tiên: tốc độ + quan sát realtime

---

## 2. Môi trường Production

- Mục đích: giám sát hệ thống và truy vết lỗi thực tế
- Output: File log (persist)
- Level: INFO (giảm noise, tránh log quá chi tiết)
- Yêu cầu quan trọng:
    - rotation file (tránh đầy ổ cứng)
    - retention (giữ log theo thời gian)

👉 Ưu tiên: ổn định + lưu trữ + phân tích hệ thống

---

## 3. Khác biệt cốt lõi

| Tiêu chí | Dev | Prod |
|----------|-----|------|
| Output | Console | File |
| Level | DEBUG | INFO |
| Mục tiêu | Debug nhanh | Monitoring + Audit |
| Log lifecycle | Không lưu | Có rotate + retention |