# Bài 3 — Theo dõi Linux host bằng Node Exporter

`docker-compose.yml` chạy Prometheus và Node Exporter trong host network mode. Node Exporter còn dùng PID namespace host để lấy thông tin host; Prometheus scrape qua `127.0.0.1:9100`. Cả hai dịch vụ chỉ bind loopback, không public web UI hay exporter port.

Các bind mounts cấp dữ liệu host vào exporter (read-only): `/proc` → `/host/proc`, `/sys` → `/host/sys`, và `/` → `/host/root`. Các tham số `--path.procfs`, `--path.sysfs`, `--path.rootfs` chỉ tới đúng các mount đó. Root mount cần thiết cho collector filesystem; mount `/proc` và `/sys` cho thông tin process/kernel/thiết bị.

`prometheus.yml` có scrape job `node` tới `127.0.0.1:9100`. Chạy và kiểm tra:

```bash
docker compose up -d
curl http://127.0.0.1:9100/metrics
curl http://127.0.0.1:9090/targets
```

Node Exporter mặc định lắng nghe TCP 9100. Metrics endpoint không có xác thực tích hợp theo mặc-default; public access có thể lộ CPU, RAM, filesystem, network/interface và thông tin vận hành khác. Không publish port ra Internet; dùng firewall, loopback, VPN/SSH tunnel, hoặc xác thực reverse proxy nếu truy cập từ xa cần thiết.

Mounts read-only tránh cho exporter sửa host filesystem, nhưng chúng vẫn cho phép đọc dữ liệu host. Tài liệu: [Node Exporter README](https://github.com/prometheus/node_exporter), [Prometheus Node Exporter guide](https://prometheus.io/docs/guides/node-exporter/).
