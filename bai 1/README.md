# Bài 1 — Khắc phục lỗi scrape metrics

Prometheus chạy trong container thì `localhost` trỏ tới chính container Prometheus, không phải host chứa backend. File `prometheus.yml` dùng `host.docker.internal:8080` để target backend chạy trên host.

Prometheus mặc định scrape đường dẫn `/metrics`; Spring Boot Actuator thường cung cấp metrics tại `/actuator/prometheus`, do đó cấu hình đã khai báo `metrics_path` rõ ràng.

Với Docker Desktop, `host.docker.internal` thường được hỗ trợ sẵn. Với Docker Engine trên Linux, khai báo mapping ở service Prometheus trong Compose:

```yaml
services:
  prometheus:
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

Trên Linux, backend cũng cần bind đến interface truy cập được từ Docker bridge (thường `0.0.0.0:8080`), không chỉ loopback. Đảm bảo Spring Boot có dependency `micrometer-registry-prometheus` và expose endpoint Prometheus, ví dụ `management.endpoints.web.exposure.include=health,prometheus`.

Tham khảo: [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) và [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/).
