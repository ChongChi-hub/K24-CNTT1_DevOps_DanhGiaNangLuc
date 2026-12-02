# Bài làm DevOps – ShopLite

Họ tên:Đào Trọng Trí
Mã sinh viên:101090
Lớp:K24-CNTT1
Repository: https://github.com/ChongChi-hub/K24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `proxy` khởi động lỗi `nginx: [emerg] "server" directive is not allowed here in /etc/nginx/nginx.conf:1` (xem qua `docker compose -f junior/docker-compose.yml logs proxy`) | Mount `./nginx/default.conf` vào `/etc/nginx/nginx.conf:ro` thay vì `/etc/nginx/conf.d/default.conf:ro` | Sửa mount trong `junior/docker-compose.yml` thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml logs proxy` và `curl -i http://localhost:8080/api/products` |
| 2 | `proxy` trả 502 Bad Gateway, log báo `host not found in upstream "shop-app"` | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;` nhưng tên service trong compose là `app` | Đổi `proxy_pass` thành `http://app:8080;` | `curl -i http://localhost:8080/api/products` trả HTTP 200 |
| 3 | `db` không khởi động được trên volume trống, báo `POSTGRES_PASSWORD` rỗng (xem ở `logs db`) | `junior/docker-compose.yml` dùng `${POSTGRES_PASSWORD}` trong khi `junior/.env.example` chỉ khai báo `DB_PASSWORD` | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD}` | `cp junior/.env.example junior/.env && docker compose -f junior/docker-compose.yml up -d --build` |
| 4 | `app` lỗi `UnknownHostException: postgres` / không kết nối được PostgreSQL (xem ở `logs app`) | `DB_HOST` trong `junior/docker-compose.yml` đặt là `postgres` thay vì tên service `db` | Đổi `DB_HOST: db` | `curl -s http://localhost:8080/actuator/health` có `"status":"UP"` và `"db":{"status":"UP"}` |
| 5 | `app` crash kết nối DB ở lần khởi động đầu tiên trên volume trống vì chạy trước khi PostgreSQL sẵn sàng | `depends_on` chỉ có `- db`, chưa có `healthcheck` và `condition: service_healthy` | Thêm `healthcheck` (`pg_isready`) cho `db`, `healthcheck` (`/actuator/health`) cho `app`, đặt `condition: service_healthy` và `restart: unless-stopped`, `mem_limit: 512m` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger sai loại ref:** `branches: ['release-*']` → sửa thành `tags: ['release-*']` để chạy khi push tag `release-*`.
2. **Sai phiên bản Java:** `java-version: '11'` → sửa thành `'17'` kèm `cache: gradle`.
3. **Sai thư mục chạy test:** `./gradlew test` chạy ở root báo không tìm thấy file → thêm `defaults.run.working-directory: app` và tách thành job `test`, job `release` dùng `needs: test` để chỉ đẩy image khi test xanh.
4. **Thiếu quyền đẩy GHCR:** thêm `permissions: contents: read, packages: write`.
5. **Sai build context và tên chủ sở hữu viết hoa:** sửa `context: .` thành `context: ./app`, chuyển `github.repository_owner` sang chữ thường (`tr '[:upper:]' '[:lower:]'`).
6. **Nâng cao (`latest` và `APP_VERSION`):** gắn thêm tag `latest`, thêm `ARG APP_VERSION=dev` / `ENV APP_VERSION=${APP_VERSION}` trong `app/Dockerfile` và truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `/api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích nguyên nhân lỗi khi chạy `junior/docker-compose.yml` và `nginx/default.conf` | Chỉ ra 5 lỗi: sai đường dẫn mount `nginx.conf`, sai upstream `shop-app`, sai `DB_HOST: postgres`, lệch biến `${POSTGRES_PASSWORD}` vs `${DB_PASSWORD}`, thiếu `healthcheck` + `condition: service_healthy` | **Giữ** toàn bộ phân tích và sửa theo đúng tên service `db`, `app`, `proxy` để không vi phạm quy ước không đổi tên dịch vụ |
| 2 | Cách viết healthcheck cho container `app` dùng `eclipse-temurin:17-jre-alpine` mà không tăng dung lượng image | Gợi ý dùng `wget -qO- http://localhost:8080/actuator/health \| grep -q '"status":"UP"'` (có sẵn trong busybox Alpine) và đặt `start_period: 30s` | **Giữ** vì không cần cài thêm `curl`, giữ image dưới 300 MB và tránh báo unhealthy khi Spring Boot đang khởi động |
| 3 | Sửa `.github/workflows/release.yml` để đẩy GHCR khi push tag `release-*`, chỉ đẩy khi test xanh, có `latest` và `/api/version` đúng tên tag | Gợi ý đổi trigger sang `tags`, thêm `permissions: packages: write`, tách job `test` và `release` (`needs: test`), lowercase `github.repository_owner`, truyền `APP_VERSION=${{ github.ref_name }}` qua `build-args` | **Giữ** toàn bộ và thêm `ARG APP_VERSION=dev` trong `app/Dockerfile` để không ảnh hưởng lúc chạy mặc định |
