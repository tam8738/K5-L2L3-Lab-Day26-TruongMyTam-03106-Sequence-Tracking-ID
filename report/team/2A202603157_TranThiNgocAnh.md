# Báo cáo cá nhân — TranThiNgocAnh-2A202603157

## 1. Thông tin thành viên

- Họ tên: Trần Thị Ngọc Ánh
- MSSV: 2A202603157
- Email: `218186026+Ngocanh203@users.noreply.github.com`
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): `11–16` (6 frame: `11, 12, 13, 14, 15, 16`; gối frame `11` với STT 3 Nguyễn Thành Tài và gối frame `16` với STT 5 Lương Quốc Việt)
- Vai trò trong nhóm: QC & Kiểm hướng/kích thước (`KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Tham gia bước hiệu chỉnh đồng thuận trên frame `0` và frame `12` để thống nhất quy chuẩn kích thước, cao độ đáy chạm mặt đường và hướng mũi cuboid trước khi tách khúc.
- Trực tiếp gán cuboid 3D (Phase 1) và nối chuỗi Track kèm `gid` đồng bộ với `SO_ID.csv` (Phase 2) cho toàn bộ đối tượng hợp lệ trong khúc `11–16`, giữ nguyên bản gốc `nop_bai/p1/goc/4.json` và `nop_bai/p2/goc/4.json`.
- Thực hiện kiểm chéo vòng tròn cho khúc `16–24` của STT 5 (Lương Quốc Việt), rà soát sai lệch kích thước (> 15%), sai lệch hướng (> 15°) tại 4 điểm nối (`3, 7, 11, 16`) và tổng hợp biên bản vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập hai frame hiệu chỉnh để đối chiếu với các thành viên về ngưỡng 40 m, tối thiểu 10 điểm LiDAR, cách đặt đáy khối sát mặt đường và quy ước không gán xe bus công cộng cỡ lớn hay xe đạp dựng không người.
- **Phase 1 (cuboid):** Hoàn thành bản gán độc lập ban đầu lưu cố định vào `nop_bai/p1/goc/4.json` (58 cuboid). Sau kiểm chéo với STT 3 tại frame `11` và đối chiếu với STT 5 tại frame `16`, chuẩn hóa lại `nop_bai/p1/4.json` (59 cuboid trên frame `11–16`, mọi khối đạt từ 37 đến 1675 điểm LiDAR, giữ kích thước ổn định theo đối tượng và cập nhật đầy đủ thuộc tính `occlusion` và `truncated`).
- **Kiểm chéo & sửa lỗi:** Khắc phục toàn bộ lỗi góp ý từ STT 3 tại frame `11` (xoay hướng `Cyclist (18.34, 4.00)` về `-171.5°` và thu chiều dài `dx` từ `2.43 m` về `1.65 m`, nới kích thước 2 `Pedestrian` vỉa hè trái lên `0.63 × 0.61 m` và `0.56 × 0.58 m`), bổ sung `Car` đỗ thứ 3 bên trái `(31.29, 6.93)` tại frame `16` và chuẩn hóa kích thước 3 `Pedestrian` bên phải để đưa frame gối `11` về **0 lỗi** và xóa sạch lỗi thiếu khối, lệch lớp, lệch kích thước tại frame gối `16`. Kiểm chéo khúc `16–24` của STT 5, phát hiện 2 `Pedestrian` vỉa hè trái ngược hướng ở frame `16`, 3 `Pedestrian` vỉa hè phải ngược hướng `0.0°` ở frame `17` cùng ca xe `gid = 16` bị che khuất tạm thời ở frame `17–20` và ghi nhận chi tiết vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Gộp các cuboid trong khúc `11–16` thành **11 `CUBOID TRACK`** và giữ **1 `CUBOID SHAPE` đơn frame** (`gid = 3` chỉ còn xuất hiện tại frame `11` trước khi rời mép phải ảnh camera ở frame `12`), ánh xạ chính xác toàn bộ 12 định danh `gid` (`1, 2, 3, 8, 9, 10, 11, 12, 13, 14, 15, 16`) khớp 100% với `SO_ID.csv`, đặt keyframe `outside` đúng thời điểm đối tượng rời vùng hiển thị (`gid = 12` tại frame `13`, `gid = 1` tại frame `14`, `gid = 8` tại frame `16`) và lưu đồng bộ vào `nop_bai/p2/4.json` cùng `nop_bai/p2/goc/4.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Biên bản QC & kiểm chéo: `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Đã hoàn thành đầy đủ cả phần gán nhãn Phase 1, Phase 2 khớp điểm nối với hai thành viên kề bên lẫn vai trò QC theo dõi 4 frame gối và ghi nhận biên bản kiểm chéo cụ thể cho khúc `16–24`, giữ nguyên vẹn tuyệt đối bản gốc `nop_bai/p1/goc/4.json` và `nop_bai/p2/goc/4.json`.
- **Bài học rút ra:**
  1. Ở các đoạn xe ghi hình đi qua gần cụm vật (như từ frame `11` đến `16`), nếu giữ nguyên kích thước `(dx, dy, dz)` ổn định theo từng Track và soi hướng di chuyển trên chuỗi liên tiếp, các lỗi lệch > 15% hoặc ngược hướng `180°` ở điểm nối sẽ giảm triệt để.
  2. Với các đối tượng bị che khuất hoàn toàn qua một vài frame giữa (như xe đỗ thứ 3 `gid = 16` ở khúc `17–20`) hoặc rời khung hình ngay tại frame gối (`gid = 3` tại frame `11`), việc ghi chú sớm trong biên bản `KIEM_CHEO.md` giúp toàn nhóm nối Track liền mạch và tránh sót `gid`.
