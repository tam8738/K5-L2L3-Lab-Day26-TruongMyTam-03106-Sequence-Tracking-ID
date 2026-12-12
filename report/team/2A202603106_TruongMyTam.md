# Báo cáo cá nhân — TruongMyTam-2A202603106

## 1. Thông tin thành viên

- Họ tên: Trương Mỹ Tâm
- MSSV: 2A202603106
- Email: tam8738@users.noreply.github.com
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): 3–7 (5 frame: `3, 4, 5, 6, 7`; gối frame `3` với STT 1 Phạm Hữu Hưng và gối frame `7` với STT 3 Nguyễn Thành Tài)
- Vai trò trong nhóm: Chủ repo GitHub & Giữ guideline (`QUYET_DINH.md`)

## 2. Phần việc phụ trách

- Thiết lập và quản trị repository GitHub chung của nhóm ở chế độ công khai (`Public`), khởi tạo cấu trúc 3 tệp sổ gốc (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`), điền thông tin phân công 5 thành viên vào `TEAM.md` và mời các thành viên làm collaborator.
- Giữ vai trò điều phối guideline: tổng hợp các quy ước đồng thuận từ bước hiệu chỉnh frame `0` và frame `12`, phân tích và ghi nhận các ca biên phát sinh trong chuỗi 25 frame vào `QUYET_DINH.md`.
- Trực tiếp gán nhãn cuboid 3D (Phase 1) và nối chuỗi Track kèm định danh `gid` toàn cục (Phase 2) cho toàn bộ đối tượng hợp lệ trong khúc frame `3–7`.
- Phối hợp đối chiếu hai điểm nối quan trọng tại frame `3` (với STT 1) và frame `7` (với STT 3); thực hiện kiểm chéo chất lượng gán nhãn cho khúc frame `7–11` của STT 3 và cập nhật biên bản vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia đối chiếu độc lập trên hai frame chuẩn để thống nhất phạm vi gán nhãn (chỉ gán đối tượng nhìn thấy trên ảnh camera 2D, khoảng cách ≤ 40 m, có ≥ 10 điểm LiDAR), không gán xe đạp dựng cố định không người lái và không gán xe bus công cộng cỡ lớn nằm ngoài 5 lớp của `GUIDELINE.md`.
- **Phase 1 (cuboid):** Hoàn thành bản gán độc lập đầu tiên lưu cố định vào `nop_bai/p1/goc/2.json` (76 cuboid). Sau đó đối chiếu kỹ từng frame `3–7` giữa ảnh camera RGB và đám mây điểm LiDAR để chuẩn hóa bản ghép `nop_bai/p1/2.json` (66 cuboid hợp lệ, mọi khối đạt từ 12 đến 1026 điểm LiDAR, đáy chạm sát mặt đường, giữ kích thước ổn định theo đối tượng): loại bỏ các khối người đi bộ đã bước ra ngoài mép phải khung hình camera 2D (từ frame `4` với người ở `y ≈ -8.26` và từ frame `7` với người ở `y ≈ -7.48`), bổ sung đủ quỹ đạo `Cyclist` làn giữa ở frame `4–7` và 2 `Pedestrian` trên vỉa hè trái lộ rõ từ frame `4–7`.
- **Kiểm chéo & sửa lỗi:** Khớp sạch `0` lỗi bất đồng tại frame gối `3` với STT 1 (`nop_bai/p1/1.json`); giảm sai lệch tại frame gối `7` với STT 3 từ `12` lỗi xuống chỉ còn `1` mục chờ STT 3 đồng bộ lớp `Van → Car` cho chiếc xe MPV xanh đậm làn đối diện (`y ≈ 3.56`). Rà soát toàn bộ khúc `7–11` (`nop_bai/p1/3.json`), chỉ rõ 4 nhóm vấn đề (lệch lớp xe xanh đậm, chiều dài `Cyclist` nhảy lên `2.18–2.22 m` ở frame `9–11`, hai khối `Pedestrian` vỉa hè trái bị co hẹp dưới `0.45 m`, chiều cao `Car` đỗ thứ 3 bị thấp `1.25 m` và thiếu thuộc tính `occlusion`) vào `KIEM_CHEO.md` cùng 5 quy ước chuẩn trong `QUYET_DINH.md`.
- **Phase 2 (tracking & `gid`):** Gộp các cuboid cùng thực thể trong khúc `3–7` thành **14 `CUBOID TRACK`** và giữ **1 `CUBOID SHAPE` đơn frame** tại frame `3` (`gid = 7`, người đi bộ vừa rời mép phải ảnh ngay sau frame gối `3` theo đúng hướng dẫn nối Track đơn frame). Tiếp nhận 13 `gid` (`1` đến `13`) tại frame gối `3` từ khúc `0–3`, cấp mới 2 `gid` (`14` và `15`) cho hai người đi bộ xuất hiện trên vỉa hè trái từ frame `4`, bật trạng thái nội suy `Occluded` tại frame `4` cho người đi bộ nền xa (`gid = 8`) khi bị che khuất tia LiDAR tạm thời và đặt `Outside` đúng thời điểm đối tượng rời vùng hiển thị, lưu đồng bộ vào `nop_bai/p2/2.json` và `nop_bai/p2/goc/2.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận quy trình nhóm: `TEAM.md`, `QUYET_DINH.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Hoàn thành đầy đủ, đúng chuẩn kỹ thuật cả phần gán nhãn cá nhân ở hai Phase lẫn trách nhiệm quản trị repo, giữ sổ quyết định guideline và kiểm chéo chi tiết cho thành viên kế tiếp; bảo toàn nguyên vẹn bản gốc trong `nop_bai/p1/goc/2.json` và `nop_bai/p2/goc/2.json`.
- **Bài học rút ra:**
  1. Trong bài toán gán nhãn 3D kết hợp đa cảm biến (LiDAR + Camera) khi đám mây điểm được quy chiếu về hệ tọa độ cố định, xe ghi hình tiến về phía trước khiến góc nhìn camera 2D thu hẹp nhanh hơn vị trí cụm điểm LiDAR; do đó bắt buộc phải soi song song ảnh RGB ở từng frame để đánh dấu `truncated` và dừng gán (`Outside`) ngay khi đối tượng rời mép ảnh 2D thay vì chỉ nhìn đám mây điểm 3D.
  2. Các dòng xe lai giữa MPV chở người và minibus cỡ nhỏ cần được người giữ guideline chốt lớp thống nhất ngay từ bước đầu để tránh lỗi lệch lớp dây chuyền qua nhiều frame gối và lỗi một `gid` mang nhiều lớp ở Phase 2.
  3. Giữ kích thước `(dx, dy, dz)` ổn định cho cùng một đối tượng ngay từ Phase 1 giúp việc gộp Track ở Phase 2 mượt mà và triệt tiêu phần lớn cảnh báo lệch kích thước quá 15% tại các điểm nối.
