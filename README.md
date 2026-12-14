# Session 15 - Bài tập 1: Sửa lỗi mất kết nối Grafana - Prometheus

## 1. Đọc log lỗi và xác định nguyên nhân

Chạy lệnh kiểm tra log của container Grafana:
```bash
docker logs grafana
```

* **Hiện tượng:** Dashboard báo `No data` hoặc lỗi truy vấn dữ liệu. Trong log xuất hiện lỗi không thể kết nối tới địa chỉ IP đã cấu hình (`dial tcp 192.168.1.15:9090: connect: connection refused` hoặc `i/o timeout`).
* **Nguyên nhân:** File cấu hình datasource đang hardcode địa chỉ IP tĩnh (`http://192.168.1.15:9090`). Khi container restart, Docker cấp phát lại địa chỉ IP động khác trong mạng bridge nên Grafana không tìm thấy Prometheus ở IP cũ.

## 2. Chỉnh sửa cấu hình `datasource.yml`

Mở file `grafana/provisioning/datasources/datasource.yml` và đổi trường `url` sang dùng tên service nội bộ của Docker Compose (`http://prometheus:9090`):

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    url: http://prometheus:9090
    access: proxy
    isDefault: true
```

## 3. Khởi động lại Grafana và kiểm tra kết nối

1. Khởi động lại service Grafana để áp dụng cấu hình mới:
   ```bash
   docker-compose up -d
   ```
   *(Hoặc chạy `docker-compose restart grafana`)*
2. Kiểm tra lại `docker logs grafana` để xác nhận không còn thông báo lỗi kết nối tới Prometheus.
3. Truy cập giao diện Grafana tại `http://localhost:3000`, vào **Connections** -> **Data sources** -> **Prometheus** và nhấn **Save & test** để kiểm tra kết nối thông qua Internal DNS của Docker, sau đó mở lại Dashboard để xác nhận dữ liệu hiển thị bình thường.