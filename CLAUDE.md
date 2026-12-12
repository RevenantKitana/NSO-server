# Hướng dẫn Quản trị & Phát triển NSO Server

## 1. Trình quản lý All-in-One
Tùy theo hệ điều hành Cloud VM, sử dụng bảng điều khiển tương ứng ở thư mục gốc:
- **`manage.bat`** (Ubuntu/Debian - `systemd`, cấu hình tại `config/server_config.ini`, `WEB_PORT=4002`):
  - **Local:** Build server (`pom.xml` -> `target/Nso-jar-with-dependencies.jar`, `mainClass`: `com.nsoz.server.NinjaSchool`), chạy local, đổi IP client, cài đặt portable JDK/Maven.
  - **Cloud VM:** 1-click build & deploy, bảng điều khiển VM (status, live log, restart), kết nối SSH, monitor tài nguyên, backup database, mở Web Admin (`tools/admin-portal/admin_server.js`), cài đặt VM mới từ A-Z (Bootstrap Full).
- **`manage-alpine.bat`** (Alpine Linux - `OpenRC + jemalloc`, cấu hình tại `config/alpine_config.ini`, `WEB_PORT=4000`):
  - Quản lý Alpine VM tối giản (512MB–2GB RAM), bootstrap OpenRC + jemalloc, deploy, backup DB, tạo tài khoản game trực tiếp (`scripts/alpine-local/create_alpine_account.ps1`) và mở Web Admin Alpine (`tools/admin-portal/admin_server_alpine.js`).

## 2. Cấu hình hệ thống tập trung
File cấu hình: `config/server_config.ini` (Ubuntu/Debian) hoặc `config/alpine_config.ini` (Alpine):
- `VM_IP`, `VM_USER`, `VM_PORT`, `SSH_KEY`, `WEB_PORT`: Thông tin kết nối Cloud VM và cổng Web Admin cục bộ.
- `SERVER_PROFILE`: Profile cấu hình và JVM (`LOW_RESOURCE`, `STANDARD`, `AUTO`):
  + `LOW_RESOURCE`: Tối ưu cho VM 1 CPU / 512MB–2GB RAM (SerialGC, Heap 320M, Stack 256k, ThreadPool nhỏ).
  + `STANDARD`: Dành cho VPS 4GB+ RAM (G1GC, Heap 2048M, hiệu năng cao).
  + `AUTO`: Tự động nhận diện RAM VM để sinh cấu hình thích ứng.

## 3. Hai nhánh mã nguồn Java (`com.nsoz` vs `com.nsoz2`)
- **`src/main/java/com/nsoz/` (V1 Reference):** Bản ổn định đang chạy production/test (port `14444`, Embedded `HttpBridge` port `8000`). Tránh phá vỡ tương thích ngược.
- **`src/main/java/com/nsoz2/` (V2 Modernization):** Bản clone tiến hóa độc lập (Strangler Fig Pattern, port `14445`, `HttpBridge` port `8081`). Toàn bộ đặc tả kiến trúc nằm trong `docs/rework/` (`00`–`11`).
- **Build:** Java 17 LTS + Maven (`pom.xml`), UTF-8 encoding, Lombok annotation processor.

## 4. Cấu trúc thư mục chính
- `docs/rework/`: Tài liệu thiết kế và lộ trình hiện đại hóa Server V2.
- `web/`: Cổng Web người chơi (Next.js) giao tiếp với `HttpBridge` tích hợp trong Java Server.
- `database/`: Database sạch (`init_nso_clean.sql`), script reset (`reset_player_data.sql`), các file cân bằng skill & dọn bảng V2 (`v2_cleanup_trash_tables.sql`).
- `config/`: Cấu hình hệ thống, SSH Key và template `config.properties.*` / `mysql.properties.*`.
- `scripts/local/`, `scripts/remote-vm/`: Script quản trị Ubuntu/Debian (`systemd`).
- `scripts/alpine-local/`, `scripts/alpine-vm/`: Script quản trị Alpine Linux (`OpenRC + jemalloc`).
- `tools/admin-portal/`: Web Admin Node.js quản lý Giftcode và mã OTP.
- `.client/`: File Game Client JAR và công cụ patch IP/Port.
- `backups/`: Bản sao lưu Database từ VM tải về.
