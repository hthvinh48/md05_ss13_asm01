# Bài 1: Khắc phục lỗi Scrape Metrics

## 1. `localhost` trỏ đi đâu?
Khi Prometheus chạy trong container, `localhost` là chính container Prometheus, không phải máy Host.
Trong container không có gì lắng nghe ở cổng 8080 nên báo `connection refused`.

## 2. Cách sửa
- Đổi target thành `host.docker.internal:8080` (hoặc `<IP_VPS>:8080`).
- Trên Linux, thêm `host.docker.internal:host-gateway` vào `extra_hosts` (xem `docker-compose.yml`).

## 3. `metrics_path`
Spring Boot Actuator cung cấp metrics tại `/actuator/prometheus`, khác mặc định `/metrics`,
nên **bắt buộc** khai báo `metrics_path: '/actuator/prometheus'`.

Backend cần có:
- Dependency `org.springframework.boot:spring-boot-starter-actuator`
- Dependency `io.micrometer:micrometer-registry-prometheus`
- Cấu hình mở endpoint (xem `application.properties`)

## 4. Chạy và kiểm tra
```bash
docker compose up -d
```
Mở `http://localhost:9090/targets`, job `backend` cần ở trạng thái `UP`.
