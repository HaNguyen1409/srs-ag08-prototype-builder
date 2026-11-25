# srs-ag08-prototype-builder

**AG-08** · Agent Node · phiên bản **1.1.0** · giấy phép MIT

> Vietnamese-language Claude skill — one independent, reusable service of the SRS-SOP agent pipeline. Machine-readable contract: [`skill.json`](skill.json).

Agent Node AG-08 (Bước 11 SOP viết SRS): dựng prototype HTML bấm thử được (hoặc nội dung chuyển sang Figma) từ danh mục màn hình AG-07, dữ liệu mẫu giả sát nghiệp vụ, nhãn bản mô phỏng, ghi chú demo, kèm manifest JSON; sửa theo delta giao diện.

## Hợp đồng giao tiếp

Skill là một dịch vụ độc lập, ghép lỏng: nhận đầu vào và trả đầu ra dưới dạng tài liệu/JSON mô tả trong [`SKILL.md`](SKILL.md), không gọi trực tiếp skill khác và không gắn với dự án cụ thể. Dùng riêng lẻ, hoặc ghép qua bộ điều phối [`srs-sop-pipeline`](https://github.com/HaNguyen1409/srs-sop-pipeline).

| Bước SOP | Việc | Loại | Nhận từ | Chuyển tới |
|---|---|---|---|---|
| 13 | Dựng prototype (áp DESIGN.md của B12a) | Agent | B12, B12a; vòng ≥ 2: B17 | B13a |

**Skill phía trước (cấp đầu vào):** [`srs-ag07-screen-flow-design`](https://github.com/HaNguyen1409/srs-ag07-screen-flow-design) `^1.0.0` · [`srs-agui-ui-design-system`](https://github.com/HaNguyen1409/srs-agui-ui-design-system) `^1.2.0` · [`srs-ag09-demo-feedback-triage`](https://github.com/HaNguyen1409/srs-ag09-demo-feedback-triage) `^1.0.0`

**Skill phía sau (dùng đầu ra):** [`srs-agui-ui-design-system`](https://github.com/HaNguyen1409/srs-agui-ui-design-system) `^1.2.0`

## Cài đặt

**Claude Code** — clone đúng phiên bản vào thư mục skill:

```bash
git clone --branch v1.1.0 https://github.com/HaNguyen1409/srs-ag08-prototype-builder.git ~/.claude/skills/srs-ag08-prototype-builder
```

Nâng cấp: `git -C ~/.claude/skills/srs-ag08-prototype-builder fetch --tags && git -C ~/.claude/skills/srs-ag08-prototype-builder checkout v<phiên-bản-mới>`.

**claude.ai / Claude Desktop** — tải `srs-ag08-prototype-builder-v1.1.0.zip` ở trang [Releases](https://github.com/HaNguyen1409/srs-ag08-prototype-builder/releases) rồi tải lên ở phần Skills trong cài đặt.

**Cả bộ** — xem [`srs-sop-skills`](https://github.com/HaNguyen1409/srs-sop-skills) (cài toàn bộ skill theo phiên bản đã khoá).

## Quản lý phiên bản

Theo [SemVer](https://semver.org/lang/vi/), áp cho hợp đồng giao tiếp của skill:

| Tăng | Khi |
|---|---|
| MAJOR | Đổi hợp đồng làm vỡ skill phía sau: đổi/bỏ trường JSON, đổi hệ mã ID, đổi bố cục tài liệu đầu ra |
| MINOR | Thêm khả năng tương thích ngược: trường tuỳ chọn, mục mới, chế độ mới |
| PATCH | Sửa câu chữ, sửa lỗi, làm rõ luật mà không đổi đầu ra |

Phát hành: sửa `SKILL.md` → tăng `version` trong frontmatter, `VERSION`, `skill.json` → thêm mục vào [`CHANGELOG.md`](CHANGELOG.md) → `python tools/check_skill.py` → commit → `git tag -a vX.Y.Z -m "vX.Y.Z"` → `git push --follow-tags`. GitHub Actions kiểm lại, chạy test và đính kèm zip vào Release.

## Giấy phép

MIT — xem [`LICENSE`](LICENSE).
