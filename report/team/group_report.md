# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Team 5 (`K5 - L2L3`)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- **Phân công & tổ chức:** Nhóm 5 người chia chuỗi 25 frame (`0–24`) theo bảng chia khúc chuẩn trong `PHOI_HOP.md` (gối nhau 1 frame tại các mốc `3, 7, 11, 16`): STT 1 Phạm Hữu Hưng (`0–3`, Trưởng nhóm & kỹ thuật ghép/kiểm), STT 2 Trương Mỹ Tâm (`3–7`, Chủ repo & giữ `QUYET_DINH.md`), STT 3 Nguyễn Thành Tài (`7–11`, giữ `SO_ID.csv` & điều phối `gid`), STT 4 Trần Thị Ngọc Ánh (`11–16`, QC giữ `KIEM_CHEO.md` & kiểm hướng/kích thước), STT 5 Lương Quốc Việt (`16–24`, tổng hợp báo cáo & soát hồ sơ LMS).
- **Hiệu chỉnh frame 0 và frame 12:** Cả 5 thành viên gán độc lập frame `0` và frame `12` ở chế độ `Shape`, sau đó so sánh số lượng vật, tên lớp, kích thước, hướng và các ca ranh giới (`≤ 40 m`, `≥ 10 điểm LiDAR`, nhìn thấy trên ảnh camera 2D). Nhóm đã thống nhất và ghi rõ **5 quy ước** vào `QUYET_DINH.md`:
  1. Không gán xe bus công cộng cỡ lớn vì nằm ngoài 5 lớp của `GUIDELINE.md`.
  2. Dừng gán ngay khi đối tượng đi khuất khỏi mép ảnh camera 2D (dù LiDAR vẫn còn điểm), đánh dấu `truncated = có` ở frame chạm mép và `Outside` ở Phase 2.
  3. Không gán xe đạp dựng cố định không có người điều khiển.
  4. Thống nhất lớp `Car` cho xe MPV VW màu xanh đậm đi ngược chiều (`y ≈ 3.5–4.1`, `gid = 13`).
  5. Với vật bị che khuất hoàn toàn ở giữa rồi hiện lại (`gid = 8`, `gid = 16`): Phase 1 chỉ vẽ tại frame nhìn thấy & ≥ 10 điểm; Phase 2 gộp chung 1 Track và 1 `gid` duy nhất, bật `Occluded (Q)` ở các frame bị che khuất hoàn toàn.
- **Kiểm chéo & bảo toàn bản gốc:** Mỗi thành viên lưu cố định bản tự gán đầu tiên vào `nop_bai/p1/goc/<STT>.json` và `nop_bai/p2/goc/<STT>.json` trước khi chỉnh sửa bản `nop_bai/p1/<STT>.json` / `nop_bai/p2/<STT>.json`. Vòng kiểm chéo `1 → 2 → 3 → 4 → 5 → 1` được ghi nhận đầy đủ 12 dòng trong `KIEM_CHEO.md`. Ở Phase 2, nhóm chốt sớm bảng `gid 1..16` trong `SO_ID.csv` và bổ sung `gid 17, 20` ở khúc cuối, đồng thời gộp Track song song trong từng khúc nên toàn chuỗi nối mượt qua cả 4 điểm nối (`3, 7, 11, 16`).

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 48 | 2 | Chỉ một người gán (23 dòng ở lần ghép đầu) và kích thước lệch quá 15% |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | Không có (18 Track nối liền mạch, khớp 18/18 dòng `SO_ID.csv`) |

- Ở Phase 1, sau kiểm chéo và đồng bộ giữa các cặp điểm nối, số dòng bất đồng giảm từ `48` xuống còn `2` cảnh báo hướng tại frame gối `16` (2 `Pedestrian` vỉa hè trái `(24.6, 8.5)` và `(24.6, 9.0)` giữa STT 4 và STT 5, đã ghi nhận chi tiết trong `KIEM_CHEO.md`); cả 3 điểm nối còn lại (`frame 3, 7, 11`) đều đạt `0` lỗi, tổng bản ghép `nop_bai/p1/nhom.json` có **251 khối**.
- Ở Phase 2, bản ghép `nop_bai/p2/nhom.json` gồm **18 Track** (`0` khối rời, `0` dòng lỗi trong `khac_biet_p2.csv`), toàn bộ `gid`, lớp, `frame_dau` và `frame_cuoi` khớp tuyệt đối 18/18 dòng với `SO_ID.csv`.

## 4. Ba ca khó nhất

1. **Xe MPV VW màu xanh đậm đi ngược chiều (frame `2–22`, `gid = 13`, `y ≈ 3.5–4.1`):** Hình dáng xe nằm ở ranh giới giữa `Car` (MPV chở người) và `Van` (minibus/xe thùng), dẫn đến bất đồng lớp ở các frame nối `7, 11, 16` (`STT 1, 2, 4` gán `Car` còn `STT 3, 5` ban đầu gán `Van`). Nhóm đối chiếu ảnh camera 2D (thân xe có cửa kính khoang hành khách, kích thước `~4.27 × 2.07 × 1.92 m`) và biểu quyết chốt thống nhất lớp **`Car`** trong `QUYET_DINH.md` (#4). Việc chốt sớm giúp loại bỏ hoàn toàn lỗi `khác lớp` ở Phase 1 và ngăn lỗi `một gid có nhiều lớp` ở Phase 2.
2. **Đối tượng bị che khuất hoàn toàn nhiều frame rồi xuất hiện lại (`gid = 8` — `Pedestrian` nền xa bên phải frame `0–15`, khuất ở frame `4` và `7–9`, hiện lại ở `10–11`; và `gid = 16` — `Car` đỗ thứ 3 bên trái frame `11–24`, bị xe `gid = 13` che kín ở frame `17–20` rồi lộ rõ lại ở `21–24`):** Nếu mỗi người xử lý khác nhau sẽ làm đứt Track thành 2 `gid` khác nhau qua điểm nối. Nhóm chốt theo `QUYET_DINH.md` (#5) và ghi chú QC trong `KIEM_CHEO.md`: Phase 1 chỉ đặt khối tại các frame nhìn thấy và đủ ≥ 10 điểm LiDAR; sang Phase 2 giữ chung **một Track và một `gid` duy nhất** xuyên suốt, đánh dấu `Occluded (Q)` ở các frame bị che hoàn toàn ở giữa để không vỡ ID.
3. **Phân biệt vùng nhìn thấy trong ảnh camera 2D với đám mây điểm LiDAR 360° (frame `0–7`, `gid = 6, 7` rời mép phải ảnh camera; 4 người đi bộ phía sau xe `x < 0`; và xe bus công cộng cỡ lớn ở frame `0–12`):** Khi chỉ nhìn point cloud 3D, các vật đi khuất khỏi mép ảnh hoặc nằm sau xe vẫn có nhiều điểm LiDAR, là nguyên nhân chính gây ra 23 dòng lỗi `chỉ một người gán` ở lần ghép Phase 1 đầu tiên. Nhóm chốt quy ước kiểm tra song song ảnh camera 2D ở từng frame (`QUYET_DINH.md` #1, #2): chỉ gán vật thấy trong ảnh, gắn `truncated = có` ở frame chạm mép, bật `Outside (O)` ngay khi rời khỏi khung hình và không gán xe bus cỡ lớn ngoài 5 lớp của guideline.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và 5 tệp báo cáo cá nhân trong `report/team/`:
- `report/team/2A202603087_PhamHuuHung.md` (STT 1 — khung `0–3`)
- `report/team/2A202603106_TruongMyTam.md` (STT 2 — khung `3–7`)
- `report/team/2A202603038_NguyenThanhTai.md` (STT 3 — khung `7–11`)
- `report/team/2A202603157_TranThiNgocAnh.md` (STT 4 — khung `11–16`)
- `report/team/2A202603127_LuongQuocViet.md` (STT 5 — khung `16–24`)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Bổ sung ảnh minh họa ca biên lớp xe:** Thêm ví dụ phân biệt trực quan giữa `Car` (MPV/SUV lớn), `Van` (xe thùng/minibus nhỏ) và các loại xe không nằm trong 5 lớp (như xe bus công cộng cỡ lớn) ngay trong `GUIDELINE.md` để nhóm không mất thời gian sửa lớp chéo qua nhiều khúc.
2. **Checklist bắt buộc trước khi xuất Phase 1:** Bổ sung bước tự kiểm 3 tiêu chí trước khi push `<STT>.json`: (a) mọi khối đều nằm trong góc nhìn camera trước (`x > 0` và thấy trên ảnh 2D), (b) đã xoay hướng `yaw ≈ 180°` cho toàn bộ vật đi ngược chiều về phía xe ghi hình, (c) kích thước `(dx, dy, dz)` của cùng một vật ổn định giữa các frame trong khúc (không co quá nhỏ `< 0.5 m` với người đi bộ hoặc nhảy dài bất thường với `Cyclist`).
3. **Chốt sớm bảng kích thước tham chiếu theo từng vật tại buổi hiệu chỉnh:** Ngoài thống nhất số lượng và lớp ở frame `0` và `12`, nên ghi luôn kích thước trung bình cho các vật chính (đặc biệt là `Cyclist` và cụm `Pedestrian` xa) vào `QUYET_DINH.md` để giảm mạnh lỗi lệch kích thước `> 15%` ở các frame gối.
4. **Quy trình Phase 2 song song:** Đưa mẹo "cả nhóm gộp Track (`M`) song song ngay từ phút 140 trong khúc của mình, chỉ truyền dây chuyền mã `gid` và chốt sớm khung `SO_ID.csv` theo thứ tự frame 0" vào `PHOI_HOP.md` để rút ngắn đáng kể thời gian chờ ghép `--track`.
