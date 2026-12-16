# Công nghệ phần mềm - Nhóm A

Môi trường Odoo 19 Community chạy bằng Docker Compose (PostgreSQL 15).

## Thành viên
| Họ tên | MSSV | GitHub |
|---|---|---|
|  |  |  |

## Cách chạy
1. Cài Docker Desktop (Windows dùng WSL 2).
2. Tạo file cấu hình từ mẫu:
   ```
   cp .env.example .env
   cp config/odoo.conf.example config/odoo.conf
   ```
   Sau đó đổi mật khẩu trong `.env` và `admin_passwd` trong `config/odoo.conf`.
3. Chạy:
   ```
   docker compose up -d
   ```
4. Mở http://localhost:8069, tạo database `odoo_lab` (bỏ chọn demo data).

## Cấu trúc
- `compose.yaml`: khai báo 2 service `db` (PostgreSQL) và `web` (Odoo).
- `config/`: file cấu hình Odoo.
- `addons/`: module tự viết của nhóm.
- `backups/`: file backup (không đẩy lên Git).
