# Báo cáo cá nhân — NguyenThanhTai-2A202603038

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thành Tài
- MSSV: 2A202603038
- Email: 150049048+NTT19@users.noreply.github.com
- STT trong nhóm (khớp `<số>.json`): 3 (`3.json`)
- Khúc phụ trách (frame): Frame `7–11` (5 frame; gối frame `7` với Tâm — STT 2, gối frame `11` với Ánh — STT 4)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`), điều phối dây chuyền truyền `gid` từ STT 1→5 ở Phase 2, kiểm tra không thiếu/trùng/sai định dạng `gid`, kiểm chéo khúc của Ánh (`11–16`)

## 2. Phần việc phụ trách

- Thiết lập môi trường CVAT `2.81.0` trên máy cá nhân, tạo task `P1` từ `cvat/d26_nhom_backup.zip` và tham gia hiệu chỉnh đồng thuận trên frame `0` và `12`.
- Thực hiện gán cuboid 3D độc lập (Phase 1) cho khúc `7–11` (5 frame), lưu bản gốc cố định tại `nop_bai/p1/goc/3.json` và phối hợp xử lý bất đồng tại 2 frame gối (`7` và `11`) trong `nop_bai/p1/3.json`.
- Thực hiện kiểm chéo vòng tròn cho khúc của Ánh (`11–16`) và ghi nhận vào `KIEM_CHEO.md`.
- Quản lý tập trung sổ ID toàn nhóm (`SO_ID.csv`), điều phối dây chuyền cấp và truyền `gid` từ STT 1→5, dựng Track và điền `gid` cho khúc `7–11` ở Phase 2 (`nop_bai/p2/goc/3.json` và `nop_bai/p2/3.json`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tự gán độc lập frame 0 (10 vật: 3 Car, 1 Truck, 6 Pedestrian) và frame 12 (17 vật: 4 Car, 1 Truck, 11 Pedestrian, 1 Cyclist); đề xuất thảo luận ranh giới 40 m, phân loại xe MPV/Van/Car và mức `occlusion` cho các nhóm người đi bộ để nhóm chốt quy ước chung trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Gán hoàn chỉnh 5 frame `7–11` chế độ `Shape`, để trống `gid`, lưu bản gốc cá nhân tại `nop_bai/p1/goc/3.json` và bản làm việc tại `nop_bai/p1/3.json` (tổng 57 cuboid trên khúc `7–11`: f7=12, f8=11, f9=11, f10=11, f11=12).
- **Kiểm chéo & sửa lỗi:**
  - Tiếp nhận 4 góp ý kiểm chéo từ Tâm (STT 2) và sửa sạch trong `nop_bai/p1/3.json` (giữ nguyên `goc/3.json`): đổi xe VW xanh đậm từ `Van` sang `Car` theo `QUYET_DINH.md`, chuẩn hóa `dx=1.60 m` cho `Cyclist` frame 9–11, nới 2 `Pedestrian` vỉa hè trái lên `0.60 × 0.65 m`, chỉnh `dz=1.48 m` và cập nhật thuộc tính `occlusion` cho các xe đỗ bị che khuất. Đạt khớp **0 lỗi** tại frame gối 7 với Tâm.
  - Kiểm chéo trực quan khúc `11–16` của Ánh (STT 4) trên CVAT, phát hiện và ghi nhận vào `KIEM_CHEO.md` các điểm cần đồng bộ tại frame gối 11 (hướng `Cyclist` lệch 172° và kích thước 2 `Pedestrian` vỉa hè trái).
- **Phase 2 (tracking & `gid`):** Lập và duy trì tập trung sổ `SO_ID.csv` đúng 6 cột tiêu đề (`gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap`), tổng hợp `gid 1–13` từ Hưng (STT 1), `gid 14–15` từ Tâm (STT 2), chốt `frame_cuoi` cho `gid 6` (frame 6) và `gid 7` (frame 3), cấp mới `gid 16` cho xe `Car` đỗ thứ 3 bên trái xuất hiện từ frame 11, giữ nguyên `gid 8` khi người đi bộ xuất hiện lại sau khi bị che khuất, và điều phối bàn giao `gid` tại frame gối 11 cho Ánh (STT 4) cùng Việt (STT 5) ở chặng cuối.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Hoàn thành đúng tiến độ các mốc Phase 1, kiểm chéo vòng tròn và điều phối sổ `SO_ID.csv`; tuân thủ nghiêm quy tắc không chỉnh sửa thư mục `goc/`.
- **Bài học rút ra:** Việc chốt sớm các ca dễ gây nhầm lớp (như xe MPV giữa `Car` và `Van`) và thống nhất bảng `gid` tập trung qua một đầu mối (`SO_ID.csv`) giúp giảm mạnh xung đột Git và loại bỏ lỗi khác lớp / vỡ ID tại các frame gối giữa các thành viên.
