# Bài 4 — Docker Compose: Prometheus và E-commerce API

Compose tạo mạng mặc định nội bộ. Prometheus truy cập backend bằng DNS tên service `ecommerce-api:8080`. Port backend không được publish ra host; `expose` chỉ khai báo cổng nội bộ.

Prometheus dashboard được bind tại `127.0.0.1:9090`, tránh public trực tiếp. Truy cập từ máy Dev qua SSH tunnel:

```bash
ssh -L 9090:127.0.0.1:9090 deploy@YOUR_SERVER
```

Thay `my-ecommerce-app:latest` bằng image của ứng dụng. Backend cần Actuator và `micrometer-registry-prometheus` để cung cấp `/actuator/prometheus`.

Bind mount `./prometheus.yml:/etc/prometheus/prometheus.yml:ro` nạp file host vào container. Sau `docker compose up -d`, sửa file host không tự động khiến Prometheus đọc lại cấu hình; gửi POST tới lifecycle API đã bật bằng `--web.enable-lifecycle`:

```bash
curl -X POST http://127.0.0.1:9090/-/reload
```

Kiểm tra target tại `http://127.0.0.1:9090/targets`. Lifecycle API không nên mở công khai.

Tài liệu: [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/), [Prometheus management API](https://prometheus.io/docs/prometheus/latest/management_api/), [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/).
