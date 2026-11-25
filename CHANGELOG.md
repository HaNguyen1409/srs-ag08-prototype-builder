# Changelog

Mọi thay đổi đáng kể của skill ghi ở đây. Định dạng theo [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/), phiên bản theo [SemVer](https://semver.org/lang/vi/).

## [Unreleased]

## [1.1.0] - 2026-11-25

### Added

- Tách thành repo độc lập (microservice skill): `skill.json` khai báo hợp đồng giao tiếp và skill phụ thuộc, CI kiểm tính nhất quán, Release tự đóng zip.
- Ẩn danh hoá: bỏ tham chiếu tới dự án áp dụng cụ thể; skill dùng được cho mọi dự án.

### Lịch sử trước khi tách repo

- Phiên bản: 1.1 (18/11/2026: nhận hệ thống giao diện từ AG-UI) · Đầu vào: danh mục màn hình AG-07 (Bước 10) + mô hình AG-06 (Bước 9) + `design_contract` AG-UI (B12a); vòng sửa giao diện: `ui_fix_list` AG-UI (B13a); từ vòng 2: delta giao diện AG-09 (Bước 15) + prototype phiên bản trước · Đầu ra bàn giao cho AG-UI B13a (kiểm giao diện), Code Node B12 (kiểm tra phủ, gắn phiên bản, phát hành link), review nội bộ (B13), demo (B14).
