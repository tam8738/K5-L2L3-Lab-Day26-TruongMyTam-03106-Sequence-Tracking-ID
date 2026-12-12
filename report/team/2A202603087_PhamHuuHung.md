# Báo cáo cá nhân — PhamHuuHung-2A202603087

## 1. Thông tin thành viên

- Họ tên: Phạm Hữu Hưng
- MSSV: 2A202603087
- Email: `113239877+hungtun@users.noreply.github.com`
- STT trong nhóm (khớp `<số>.json`): 1 (`1.json`)
- Khúc phụ trách (frame): `0–3` (4 frame đầu chuỗi; gối frame `3` với STT 2 — Trương Mỹ Tâm)
- Vai trò trong nhóm: Trưởng nhóm & Kỹ thuật ghép/kiểm (`TEAM.md`, `tools/ghep.py`, `tools/kiem_tra.py`, chốt các mốc push, mở đầu dây chuyền cấp `gid`)

## 2. Phần việc phụ trách

- Điều phối phân công 5 thành viên theo bảng chia khúc nhóm 5 người (`0–3`, `3–7`, `7–11`, `11–16`, `16–24`), lập kế hoạch phối hợp và bộ mẫu bàn giao cho cả nhóm (`ke-hoach-lab-day26-team5.md`).
- Cập nhật thông tin thành viên trong `TEAM.md`, đồng bộ repo nhóm và kiểm tra quyền cộng tác GitHub.
- Tham gia hiệu chỉnh đồng thuận frame `0` và frame `12`, gán cuboid 3D Phase 1 cho khúc `0–3`, kiểm chéo khúc `3–7` của STT 2 (Trương Mỹ Tâm) và khớp điểm nối tại frame `3`.
- Chạy `tools/ghep.py` cho cả Phase 1 và Phase 2 (`--track`), rà soát `khac_biet_p1.csv` / `khac_biet_p2.csv`, cung cấp số liệu bất đồng cho báo cáo nhóm, kiểm tra hợp lệ bằng `tools/kiem_tra.py --so-nguoi 5` và chốt các mốc commit/push của nhóm.
- Thực hiện Phase 2 (Merge cuboid thành Track và cấp dải `gid` `1..13`) cho khúc `0–3` và bàn giao toàn bộ 13 `gid` tại frame gối `3` cho STT 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame `0` và frame `12` (chế độ `Shape`, để trống `gid`), đối chiếu kết quả cùng nhóm để chốt 5 quy ước trong `QUYET_DINH.md` (không gán xe bus cỡ lớn giữa đường, chỉ gán vật thấy trong ảnh camera 2D, thống nhất lớp `Car` cho xe MPV VW xanh đậm đi ngược chiều và giữ kích thước `Cyclist` ổn định).
- **Phase 1 (cuboid):** Gán tay hoàn chỉnh khúc `0–3` gồm 12 khối ở frame `0–1` (`2 Car`, `1 Cyclist`, `9 Pedestrian`) và bổ sung chiếc `Car` MPV xanh đậm ở frame `2–3` (13 khối/frame), lưu nguyên bản gốc tại `nop_bai/p1/goc/1.json` trước khi chỉnh sửa bản `nop_bai/p1/1.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `3–7` của STT 2 (Tâm), phát hiện và báo lỗi 4 `Pedestrian` ngoài vùng ảnh camera (`x < 0`), thiếu `Cyclist` (`26.6, 4.2`), lỗi hướng `yaw` chưa xoay `180°` cho vật đi ngược chiều và 2 `Pedestrian` lệch kích thước > 15% tại frame gối `3`. Đã phối hợp cùng STT 2 đưa điểm nối frame `3` từ 14 dòng bất đồng về **0 lỗi**.
- **Phase 2 (tracking & `gid`):** Tạo task `P2` từ `nhom_p1.zip`, gộp cuboid khúc `0–3` thành 13 `CUBOID TRACK` tương ứng `gid = 1..13` khớp 100% với `SO_ID.csv` (`gid 1..12` từ frame `0`, `gid 13` từ frame `2`; chốt `gid 7` rời mép ảnh sau frame `3`), kiểm tra trực quan bằng `Color by → Instance`, lưu bản gốc `nop_bai/p2/goc/1.json` và bản nộp `nop_bai/p2/1.json`, đồng thời chạy ghép `--track` và tự kiểm `kiem_tra.py --phase 2 --so-nguoi 5`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép nhóm & kiểm tra: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv` (`nguoi_cap = 1`, `gid 1..13`), `KIEM_CHEO.md` (biên bản `STT 1 → STT 2`)

## 5. Tự đánh giá và bài học rút ra

- Việc hiệu chỉnh kỹ ngay từ frame `0` và `12` và chốt sớm các ca dễ gây bất đồng (như xe bus không thuộc 5 lớp, vật khuất khỏi mép ảnh 2D, và lớp `Car` thay vì `Van` cho xe MPV xanh đậm) giúp giảm rất mạnh số lỗi khi chạy `tools/ghep.py` ở cả Phase 1 và Phase 2.
- Chạy so sánh sớm từng cặp điểm nối (`1–2`, `2–3`, `3–4`, `4–5`) thay vì chờ gom một lần ở phút cuối giúp các thành viên phát hiện sớm lỗi hệ thống (như quên xoay hướng `yaw = 180°` cho vật đi ngược chiều hoặc để box quá mảnh vượt ngưỡng lệch 15%).
- Ở Phase 2, cho cả 5 người gộp Track (`M`) song song ngay từ đầu trong khi chốt sẵn bảng `gid` theo thứ tự xuất hiện ở frame `0` giúp loại bỏ hoàn toàn thời gian chờ dây chuyền và giữ 100% Track liền mạch qua 4 điểm nối (`3, 7, 11, 16`).
