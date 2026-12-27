# 🦆 Duck Cop — COI-XE-SMART (Web Release)

Trang phát hành công khai cho **Duck Cop / Còi Xe ESP32-C3 Speed FX** của **TỰ LÀM ĐIỆN TỬ (Phạm Ngọc Tỷ)**.

- 🌐 Web Studio (GitHub Pages): https://phamngocty.github.io/duck-cop-web/
- 📖 Hướng dẫn kỹ thuật: https://phamngocty.github.io/duck-cop-web/huong-dan.html
- 📦 Repo web này: https://github.com/phamngocty/duck-cop-web
- 🔧 Firmware & mã nguồn chính: https://github.com/phamngocty/duck-cop
- 🚀 Bản phát hành firmware/tool: https://github.com/phamngocty/duck-cop/releases

## Nội dung thư mục

| Đường dẫn | Công dụng |
| :--- | :--- |
| `index.html` | Web Studio nạp tiếng còi trực tuyến (Web Serial + công cụ sửa âm) |
| `huong-dan.html` | Hướng dẫn sử dụng đầy đủ |
| `esptool-bundle.js`, `esptool.exe` | Công cụ nạp ESP32-C3 dùng trong trình duyệt và offline Windows |
| `sound_bank.bin` | Ngân hàng 20 slot (19 âm mẫu + Slot 19 dự phòng) |
| `GIAO KHACH/` | Gói giao khách hàng: hướng dẫn, `nap_tieng_coi.bat`, `01_NAP_NHAC_NHANH/` (Web Studio offline, script Python, `esptool.exe`, âm mẫu) |
| `.nojekyll` | Tắt Jekyll để phục vụ file tĩnh nguyên trạng |
| `LICENSE` | Giấy phép MIT |

## Tải gói giao khách

- Gói `GIAO KHACH/` (thư mục đầy đủ, dùng trực tiếp trên máy tính): https://github.com/phamngocty/duck-cop-web/tree/master/GIAO%20KHACH
- Hướng dẫn khách hàng: https://phamngocty.github.io/duck-cop-web/GIAO%20KHACH/huong-dan.html
- Bản phát hành firmware và file ZIP: https://github.com/phamngocty/duck-cop/releases

## Đồng bộ nguồn

Thư mục `release/web/` trong repo chính `phamngocty/duck-cop` là nguồn chuẩn (single source of truth). Khi sửa web hay gói giao khách, sửa tại đây rồi chạy lại `tools/sync_release_web.py` ở repo chính để cập nhật `docs/` và `release/GIAO KHACH/`.

## Giấy phép

MIT License — © 2026 Phạm Ngọc Tỷ (TỰ LÀM ĐIỆN TỬ).
