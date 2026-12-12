# NSO Game Server - Cloud VM Management Hub & V2 Modernization

Hệ thống quản lý, phát triển và vận hành NSO Game Server trên Cloud VM (hỗ trợ cả **Ubuntu/Debian systemd** và **Alpine Linux OpenRC + jemalloc**), kèm nhánh tái cấu trúc **Server V2 (`com.nsoz2`)** và **Cổng Web Next.js (`web/`)**.

## 🚀 Quản trị hệ thống

Tùy theo hệ điều hành của Cloud VM, sử dụng bảng điều khiển tương ứng ở thư mục gốc:
- **`manage.bat`** (Ubuntu/Debian - `systemd`, đọc cấu hình từ `config/server_config.ini`):
  - **1-Click Build & Deploy lên Cloud VM** (build JAR -> backup JAR cũ trên VM -> upload JAR mới -> restart service).
  - **Cài đặt toàn diện Cloud VM mới tinh từ A-Z** (Java 17, MariaDB, Swap 4GB, Firewall, Data & Database sạch).
  - **Kiểm tra trạng thái & Điều khiển VM** (live log, start/stop/restart service, kết nối SSH, giám sát CPU/RAM/Disk/Uptime).
  - **Sao lưu Database từ VM về máy cá nhân** (lưu trữ trong `backups/`).
  - **Mở Web Admin Quản trị** (`http://localhost:4002` theo `WEB_PORT` trong `config/server_config.ini`) để phát Giftcode & Mã OTP.
  - **Cấu hình IP / Port cho Game Client JAR** (`.client/`).
- **`manage-alpine.bat`** (Alpine Linux - `OpenRC + jemalloc`, đọc cấu hình từ `config/alpine_config.ini`):
  - Bộ công cụ quản trị độc lập tối ưu cho VM Alpine siêu nhẹ (512MB–2GB RAM), hỗ trợ bootstrap, deploy, backup DB, tạo tài khoản game trực tiếp và mở Web Admin Alpine (`http://localhost:4000`, `tools/admin-portal/admin_server_alpine.js`).

## 🏗️ Kiến trúc mã nguồn & Các phân hệ

- **`src/main/java/com/nsoz/` (V1 Reference):** Lõi máy chủ Java 17 / Netty / HikariCP ổn định, tích hợp sẵn **`HttpBridge`** (port `8000`) thay cho tiến trình Node.js rời để tiết kiệm ~48MB RAM.
- **`src/main/java/com/nsoz2/` (V2 Modernization):** Bản tiến hóa độc lập theo mô hình Strangler Fig (port `14445`, `HttpBridge` port `8081`):
  - Tách `Controller` thành 5 Packet Controller Routers (`Auth`, `Spatial`, `Combat`, `Inventory`, `Social`).
  - Phân rã `Char.java` thành 5 Domain Components (`Spatial`, `CharacterState`, `Combat`, `Inventory`, `Social`) và 6 Handler chuyên trách (`CharBase`, `CharNpcHandler`, `CharItemHandler`, `CharBlacksmithHandler`, `CharCombatHandler`, `CharInventoryHandler`, `CharPersistenceHandler`).
  - Tích hợp 3-Layer Combat Engine, `SingleRollCombatResolver`, Multiplicative Stacking, 5-Tier Equipment Quantization, Compact Tuple Serialization, Event-Driven Quest Observer (`EventBus`), Zone Hibernation và Transaction Lock 2 chiều khi giao dịch.
- **`web/`:** Cổng Web người chơi (Next.js) giao tiếp với `HttpBridge` qua token bảo mật (`x-bridge-token`) để đăng ký tài khoản bằng OTP, xem trạng thái server, giftcode và tải client.

## 📁 Cấu trúc thư mục

- `manage.bat` / `manage-alpine.bat`: Bảng điều khiển quản trị viên cho Ubuntu/Debian và Alpine Linux.
- `docs/rework/`: Bộ tài liệu kiến trúc & đặc tả tái cấu trúc Server V2 (`00` – `11`).
- `COMBAT_STATS_INTERACTION_SYSTEM.md`, `TAI_LIEU_THIET_KE_CONG_THUC_SAT_THUONG.md`, `STAT_COMBAT_REFACTOR_SPEC.md`: Tài liệu phân tích công thức toán học & hệ thống chỉ số chiến đấu.
- `SKILLS_SYSTEM_OF_6_CLASSES_GUIDE.md`, `CHI_TIET_KY_NANG_6_PHAI_VA_TUNG_CAP.md`: Tài liệu hệ thống kỹ năng 6 môn phái.
- `CHARACTER_STATS_AND_ITEM_OPTIONS_GUIDE.md`, `ITEM_OPTION_STANDARDIZATION_SPEC.md`: Tài liệu chỉ số nhân vật & chuẩn hóa 162 Option trang bị (ID 0–161).
- `DATABASE_AND_GAME_BALANCE_GUIDE.md`: Hướng dẫn cơ sở dữ liệu và cân bằng game.
- `database/`: Database sạch (`init_nso_clean.sql`), reset dữ liệu (`reset_player_data.sql`), các bản vá cân bằng kỹ năng (`update_skills_15_20.sql`, `update_skill_25_bow.sql`, `reduce_passive_speed_40.sql`) và script dọn bảng rác V2 (`v2_cleanup_trash_tables.sql`).
- `config/`: Cấu hình hệ thống (`server_config.ini`, `alpine_config.ini`), SSH key và các profile `config.properties.*` / `mysql.properties.*` (`low`, `standard`, `prod`).
- `scripts/local/`, `scripts/remote-vm/`: Script vận hành trên máy cá nhân và Cloud VM Ubuntu/Debian (`systemd`).
- `scripts/alpine-local/`, `scripts/alpine-vm/`: Script vận hành cho Alpine Linux VM (`OpenRC + jemalloc`).
- `tools/admin-portal/`: Web Admin Node.js quản lý Giftcode và mã OTP (`admin_server.js` và `admin_server_alpine.js`).
- `.client/`: Thư mục chứa client game JAR và công cụ patch IP/Port.
- `backups/`: Thư mục lưu các bản sao lưu database từ VM tải về.
