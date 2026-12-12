# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|

## Phạm vi QC của Ánh (STT 4)

- Kiểm chéo khúc của Việt (STT 5, frame 16–24), tập trung frame nối 16.
- Rà hướng và kích thước cuboid ở các điểm nối 3, 7, 11, 16 và trong `khac_biet_p1.csv` / `khac_biet_p2.csv`.
- Phase 2: tua bản ghép theo màu Instance, kiểm Track và `gid` qua các điểm nối.

## Bàn giao Phase 1 của Ánh (STT 4, frame 11–16)

1. **Lưu trong CVAT:** đã nhận được backup task `P1` sau khi Ánh báo hoàn tất phần gán.
2. **Backup:** dùng file `4.json.zip`; trong ZIP, `annotations.json` ở thư mục gốc có 58 cuboid cho frame 11–16. `data/annotations.json` rỗng.
3. **Nộp JSON:** cùng bản annotation đã được chép vào `nop_bai/p1/4.json` và `nop_bai/p1/goc/4.json`. Giữ nguyên bản trong `goc/`.

**Trạng thái kiểm chéo:** chưa có `nop_bai/p1/5.json` hoặc báo cáo ghép để kiểm khúc Việt và điểm nối frame 16. Chưa ghi nhận lỗi hay xác nhận sửa khi chưa đối chiếu dữ liệu.
