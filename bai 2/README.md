# Bài 2 — Bật Prometheus metrics bằng Spring Boot Actuator

`build.gradle` là block dependency để merge vào dự án Gradle cũ; nếu dự án đã có `dependencies { }`, chỉ thêm hai dependency, tránh tạo block lồng/trùng.

Dependency Prometheus còn thiếu là `io.micrometer:micrometer-registry-prometheus`; Actuator đơn lẻ không tạo Prometheus registry endpoint.

`application.yml` chỉ expose `health` và `prometheus` qua HTTP, loại trừ `env`/`shutdown`, đồng thời disable endpoint shutdown tường minh. Endpoint mặc định là `/actuator/prometheus`.

Không nên expose management endpoints công khai; giới hạn truy cập bằng mạng/firewall và Spring Security khi phù hợp.

Tài liệu: [Spring Boot Actuator endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html), [Micrometer Prometheus registry](https://docs.micrometer.io/micrometer/reference/implementations/prometheus.html).
