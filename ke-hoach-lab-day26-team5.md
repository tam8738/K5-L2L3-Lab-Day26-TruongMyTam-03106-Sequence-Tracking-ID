# Kế hoạch Lab Day 26 · Team 5 người (Sequence Tracking ID)

- **Repo đã clone:** `K5-L2L3-Lab-Day26-TruongMyTam-03106-Sequence-Tracking-ID`
- **URL gốc:** `https://github.com/tam8738/K5-L2L3-Lab-Day26-TruongMyTam-03106-Sequence-Tracking-ID`
- **Mục tiêu:** Nhóm 5 người (**Hưng, Tài, Tâm, Ánh, Việt**) gán cuboid 3D (Phase 1) và nối Track + cấp `gid` thống nhất (Phase 2) cho chuỗi **25 frame** (`0–24`) LiDAR + camera trên **CVAT 2.81.0**, ghép thành 1 chuỗi duy nhất không vỡ ID qua điểm nối.
- **Tổng thời lượng:** **240 phút** (4 tiếng).
- **Cơ cấu điểm:** **70 điểm nhóm** (`C1` 30đ + `C3` 30đ + `C5` 10đ) + **30 điểm cá nhân** (`C2` 20đ + `C4` 10đ chấm trên thư mục `goc/`).

> **5 quy tắc sống còn (vi phạm là mất điểm ngay):**
> 1. **Đổi tên repo & bật Public:** Theo `SUBMISSION.md`, repo nộp nhóm phải để `public` và theo mẫu `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID` (hiện repo đang mang tên cá nhân `...TruongMyTam-03106...` — Tâm kiểm tra/đổi tên theo mẫu nhóm trước khi làm).
> 2. **Tuyệt đối không sửa thư mục `goc/`:** Lưu bản tự gán vào `nop_bai/p1/goc/<STT>.json` và `nop_bai/p2/goc/<STT>.json` **trước** khi sửa theo kiểm chéo. Sửa bản trong `goc/` sẽ bị trừ hoặc mất **30 điểm cá nhân**.
> 3. **Khóa cứng `nop_bai/p1/` trước phút 130:** Push commit có lời nhắn `Phase 1` trước phút 130. Sau mốc này không chỉnh sửa bất kỳ tệp nào trong `nop_bai/p1/`.
> 4. **Luôn truyền đủ 5 tệp & `--so-nguoi 5`:** Khi chạy `tools/ghep.py` phải truyền đủ `1.json` → `5.json`; khi chạy `tools/kiem_tra.py` bắt buộc dùng `--so-nguoi 5`; chép `nhom_p1.json` → `nop_bai/p1/nhom.json` (và `nhom_p2.json` → `nop_bai/p2/nhom.json`), **không để tên `nhom_p1.json`/`nhom_p2.json`**.
> 5. **Cả 5 người tự nộp link lên LMS:** Dùng chung 1 repo nhóm nhưng ai không tự dán link lên LMS bằng tài khoản cá nhân sẽ bị tính chưa nộp.

---

## 1. Phân công 5 thành viên

Khúc frame được chia theo bảng nhóm 5 người trong `PHOI_HOP.md` và `tools/ghep.py` (đầu đoạn đông vật hơn nên ít frame hơn; 2 khúc kề nhau gối đúng **1 frame**). Vòng kiểm chéo chạy theo quy tắc người `k` kiểm người `k+1` (người 5 kiểm người 1).

| STT (`<số>.json`) | Thành viên | Khúc frame (gán) | Frame gối cần khớp | Kiểm chéo khúc của | Vai trò chính & Sổ phụ trách |
| --: | --- | --- | --- | --- | --- |
| **1** | **Hưng** | `0–3` (4 frame) | Frame `3` (với Tâm) | **Tâm** (`3–7`) | **Trưởng nhóm & Kỹ thuật ghép/kiểm:** giữ `TEAM.md`, chạy `tools/ghep.py` & `tools/kiem_tra.py`, chốt commit/push mốc `Phase 1` và nộp cuối, mở màn cấp `gid` từ `1`. |
| **2** | **Tâm** | `3–7` (5 frame) | Frame `3` (Hưng), `7` (Tài) | **Tài** (`7–11`) | **Chủ repo GitHub & Giữ guideline:** bật `public`/đổi tên repo/mời 4 bạn làm collaborator; giữ `QUYET_DINH.md`, tổng hợp kết quả hiệu chỉnh frame 0 & 12 và chốt ca khó/bất đồng. |
| **3** | **Tài** | `7–11` (5 frame) | Frame `7` (Tâm), `11` (Ánh) | **Ánh** (`11–16`) | **Giữ sổ ID (`SO_ID.csv`):** quản lý danh sách `gid` toàn nhóm, điều phối dây chuyền truyền `gid` từ STT 1→5 ở Phase 2, kiểm tra không thiếu/trùng/sai định dạng `gid`. |
| **4** | **Ánh** | `11–16` (6 frame) | Frame `11` (Tài), `16` (Việt) | **Việt** (`16–24`) | **QC & Kiểm hướng/kích thước:** giữ `KIEM_CHEO.md`, đôn đốc kiểm chéo vòng tròn và trạng thái sửa; rà lệch kích thước (>15%), lệch hướng (>15°) tại 4 điểm nối (`3, 7, 11, 16`) và trong `khac_biet*.csv`. |
| **5** | **Việt** | `16–24` (9 frame) | Frame `16` (Ánh) | **Hưng** (`0–3`) | **Viết báo cáo & Soát hồ sơ nộp:** tổng hợp `report/team/group_report.md` (ghi số liệu bất đồng trước/sau & 3 ca khó), nhắc đủ 5 tệp `report/team/<MSSV>_<HoTen>.md` và xác nhận 5/5 người nộp LMS. |

### Sơ đồ phối hợp nhanh

- **Dây chuyền gối frame & truyền `gid`:** `Hưng (0–3)` —[f.3]→ `Tâm (3–7)` —[f.7]→ `Tài (7–11)` —[f.11]→ `Ánh (11–16)` —[f.16]→ `Việt (16–24)`
- **Khi ghép (`ghep.py`), ai giữ quyền ưu tiên ở frame gối:** Frame `3` lấy từ Hưng, frame `7` lấy từ Tâm, frame `11` lấy từ Tài, frame `16` lấy từ Ánh. Tuy nhiên **hai người kề nhau bắt buộc phải sửa khớp nhau** để `khac_biet*.csv` về 0 lỗi.
- **Vòng kiểm chéo:** `Hưng → Tâm → Tài → Ánh → Việt → Hưng`

---

## 2. Quy trình chi tiết từng bước & Tin nhắn phối hợp

---

### Bước 1 · Phút 0–20 (CP1): Dựng môi trường CVAT 2.81.0, chuẩn hóa repo và mở task `P1`

#### Ý nghĩa
Đảm bảo cả 5 máy chạy đúng **CVAT 2.81.0**, mở được cùng dữ liệu `cvat/d26_nhom_backup.zip` (đủ point cloud, ảnh camera, 5 lớp, 25 frame `0–24`) và dùng chung **một repo fork public** đã ánh xạ đúng `STT 1..5 ↔ 1.json..5.json ↔ MSSV`. Nếu sai phiên bản CVAT hoặc sai STT trong `TEAM.md`, đến lúc ghép sẽ lỗi định dạng backup hoặc không chấm được 30 điểm cá nhân (`C2`, `C4`).

#### Việc cần làm
1. **Tâm (Chủ repo):**
   - Kiểm tra tên repo fork theo đúng mẫu `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID` (hỏi Coach xác nhận `<Level>` và `<TenNhom>` nếu cần đổi tên repo `...TruongMyTam-03106...`), chắc chắn repo đang **Public**.
   - Vào **Settings → Collaborators** mời Hưng, Tài, Ánh, Việt và gửi URL HTTPS lên nhóm.
2. **Hưng (Trưởng nhóm):**
   - Chép 3 tệp `mau/QUYET_DINH.md`, `mau/SO_ID.csv`, `mau/KIEM_CHEO.md` ra **thư mục gốc** của repo (không xóa thư mục `mau/`).
   - Gom Họ tên, MSSV, Email của cả 5 người, điền đủ 5 dòng vào `TEAM.md` (xóa sạch mọi placeholder `<Level>`, `<TenNhom>`, `<HoVaTen>`, `<MSSV>`, `<số>`, `...`).
   - Commit khung ban đầu (`Setup team and tracking logs`) và push lên repo nhóm.
3. **Cả 5 người (làm song song):**
   - Clone repo nhóm bằng URL HTTPS (hoặc `git pull` nếu đã clone).
   - Bật Docker Desktop, chạy CVAT `v2.81.0` tại `http://localhost:8080`, bấm tên tài khoản góc phải → **About** kiểm tra đúng `2.81.0`.
   - Vào **Tasks → + → Create from backup** → chọn `cvat/d26_nhom_backup.zip`. Đổi ngay tên task mặc định `d26v2-nhom-25` thành **`P1`**.
   - Mở job `P1`, xác nhận thấy point cloud, ảnh camera, 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), frame `0–24`, chưa có khối nào.
   - Đọc nhanh `GUIDELINE.md` (quy tắc 40 m, ≥ 10 điểm LiDAR, thấy trong ảnh camera, không gán bóng phản chiếu, phân biệt `Pedestrian` dắt xe đạp vs `Cyclist` ngồi trên xe đạp).

#### Sản phẩm đầu ra
- Repo fork public có đủ 5 collaborator, `TEAM.md` đã điền đủ 5 dòng, 3 tệp sổ nằm ở thư mục gốc.
- 5/5 máy mở được task `P1` không lỗi.

#### Tin nhắn mẫu

**Tin nhắn 1A — Tâm → Cả nhóm (ngay phút 0–5):**
> Mọi người ơi, mình đã mở repo nhóm ở chế độ Public và gửi lời mời Collaborator cho cả 4 bạn rồi nhé: `[DÁN LINK HTTPS REPO]`.
> Mọi người accept invite, clone về máy và gửi lại giúp Hưng thông tin theo mẫu để điền `TEAM.md`:
> `Họ tên đầy đủ | MSSV | Email (hoặc email GitHub noreply)`

**Tin nhắn 1B — Hưng → Cả nhóm (khoảng phút 12, sau khi push `TEAM.md` & 3 sổ):**
> Mình đã điền đủ 5 thành viên vào `TEAM.md` và chép 3 sổ (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`) ra thư mục gốc rồi nhé.
> Thứ tự STT và khúc của nhóm:
> - STT 1 Hưng: `0–3`
> - STT 2 Tâm: `3–7`
> - STT 3 Tài: `7–11`
> - STT 4 Ánh: `11–16`
> - STT 5 Việt: `16–24`
> Mọi người `git pull`, mở CVAT 2.81.0, tạo task từ `cvat/d26_nhom_backup.zip`, đổi tên task thành `P1` rồi nhắn `OK P1` lên nhóm để phút 20 mình vào hiệu chỉnh frame 0 và 12 luôn nha.

**Tin nhắn 1C — Từng thành viên → Nhóm (xác nhận sẵn sàng):**
> `[Tên]` OK P1 — đã check CVAT 2.81.0, thấy đủ point cloud, ảnh camera, 5 lớp, frame 0–24 trống.

---

### Bước 2 · Phút 20–40 (CP2): Hiệu chỉnh đồng thuận trên Frame 0 và Frame 12

#### Ý nghĩa
Trước khi tách ra làm độc lập, cả 5 người phải "cân chỉnh thước đo" trên cùng 2 frame đại diện (frame `0` đông vật ở đầu chuỗi, frame `12` ở giữa chuỗi). Bước này giúp **giảm mạnh bất đồng về số lượng vật, ranh giới 40 m / 10 điểm, cách phân biệt `Car`/`Van`/`Truck` và cách ước lượng kích thước vật bị che khuất** — trực tiếp tăng điểm `C1`, `C2` và tạo bằng chứng bắt buộc cho `QUYET_DINH.md` (`C5`).

#### Việc cần làm
1. **Phút 20–30 (Cả 5 người làm độc lập):**
   - Mỗi người tự gán **frame 0** và **frame 12** trong task `P1` bằng chế độ **Shape** (chưa dùng Track, để trống `gid`).
   - Ghi nhanh số vật gán được ở từng frame và danh sách các ca phân vân (ví dụ: xe ở rìa 40 m, xe bị khuất nửa thân, SUV hay Van, người dắt xe đạp...).
2. **Phút 30–40 (Tâm điều phối, cả nhóm so sánh & chốt):**
   - Đặt màn hình cạnh nhau (hoặc đọc số lượng & mô tả từng vật ở frame 0 và frame 12).
   - So sánh: số lượng vật, lớp, kích thước (ôm sát thân, không tính gương/ăng-ten, đáy chạm mặt đường), hướng mũi khối, thuộc tính `occlusion`/`truncated`/`uncertain`.
   - Với mọi ca khác nhau hoặc guideline chưa nói rõ: xem lại ảnh camera + point cloud, biểu quyết nhanh, **Tâm chốt và ghi từng dòng vào `QUYET_DINH.md`**, sau đó commit và push.
3. **Dọn gọn trước khi vào Phase 1:**
   - **Tài, Ánh, Việt** có thể xóa các khối ở frame 0 (hoặc để nguyên cũng không sao vì `ghep.py` tự lọc đúng khúc, nhưng xóa cho đỡ rối mắt).
   - **Hưng, Tâm, Tài, Việt** có thể xóa các khối ở frame 12 (riêng **Ánh** giữ lại frame 12 vì nằm trong khúc `11–16` và chỉnh lại đúng theo bản đã chốt).

#### Sản phẩm đầu ra
- `QUYET_DINH.md` có ít nhất các dòng quy ước thực tế rút ra từ buổi hiệu chỉnh frame 0 và frame 12.
- Cả 5 người thống nhất 100% số lượng vật và tên lớp trên frame 0 & frame 12.

#### Tin nhắn mẫu

**Tin nhắn 2A — Từng thành viên → Tâm & Nhóm (phút 30):**
> `[Tên]` xong hiệu chỉnh:
> - Frame 0: `[X]` vật (`[VD: 4 Car, 1 Van, 2 Pedestrian]`). Ca phân vân: `[VD: xe trắng góc trái xa khoảng 38–40m có 11 điểm; xe tải nhỏ bên phải là Van hay Truck]`.
> - Frame 12: `[Y]` vật (`[VD: 3 Car, 1 Cyclist]`). Ca phân vân: `[VD: người đứng sau cột bị che >50%]`.

**Tin nhắn 2B — Tâm → Cả nhóm (phút 40, sau khi chốt và push `QUYET_DINH.md`):**
> Nhóm đã chốt chuẩn hiệu chỉnh frame 0 & frame 12 và mình đã cập nhật + push `QUYET_DINH.md` lên repo rồi nhé. Mọi người `git pull` để xem lại các điểm chốt:
> 1. `[VD: Xe thùng trắng ở frame 0 góc phải -> gán Van, kích thước khoảng 4.8x1.9x2.0m]`
> 2. `[VD: Xe ở rìa xa frame 0 -> dưới 10 điểm / ngoài 40m -> KHÔNG gán]`
> 3. `[VD: Đáy cuboid căn sát cụm điểm mặt đường ở góc nhìn Side/Front, không để lơ lửng]`
> Bắt đầu vào **Phase 1 (phút 40–110)** theo đúng khúc của mình nhé! Ai không giữ frame 0 hoặc 12 có thể xóa 2 frame đó cho gọn (Ánh nhớ giữ lại frame 12 đã chỉnh chuẩn).

---

### Bước 3 · Phút 40–110 (CP3a): Phase 1 — Gán cuboid độc lập theo khúc & Lưu bản gốc `goc/`

#### Ý nghĩa
Đây là giai đoạn tạo ra toàn bộ dữ liệu cuboid 3D của bài lab. Bản xuất ra ngay cuối bước này được lưu cố định vào `nop_bai/p1/goc/<STT>.json` để chấm **20 điểm cá nhân (`C2`)**, đồng thời là đầu vào cho kiểm chéo và ghép thành bản nhóm (`C1`, 30 điểm). Gán kỹ ngay từ đầu (soi đủ 3 hình chiếu Top/Side/Front + ảnh camera) sẽ giúp bước ghép phút 110–130 trôi chảy, không bị trễ mốc `Phase 1`.

#### Việc cần làm (Cả 5 người làm song song)
1. Chỉ gán đúng khúc của mình (kể cả **frame gối** ở hai đầu khúc):
   - **Hưng (`1.json`):** frame `0, 1, 2, 3`
   - **Tâm (`2.json`):** frame `3, 4, 5, 6, 7`
   - **Tài (`3.json`):** frame `7, 8, 9, 10, 11`
   - **Ánh (`4.json`):** frame `11, 12, 13, 14, 15, 16`
   - **Việt (`5.json`):** frame `16, 17, 18, 19, 20, 21, 22, 23, 24`
2. Dùng công cụ **Cuboid → chế độ Shape** (tuyệt đối chưa dùng Track). Điền đủ `occlusion` (`0/1/2`), `truncated` (`có/không`), `uncertain` (`có/không`). **Để trống `gid`**.
3. Soi đủ **3 hình chiếu (Top, Side, Front)** và đối chiếu ảnh camera cho từng khối; bấm `Ctrl+S` / `Cmd+S` liên tục.
4. Gặp ca khó chưa có trong guideline: nhắn ngay hỏi **Tâm** để thống nhất kịp thời và bổ sung `QUYET_DINH.md`.
5. **Xuất file đúng chuẩn (phút 100–110):**
   - Lưu `Ctrl+S` / `Cmd+S` lần cuối trong task `P1`.
   - Ra trang **Tasks** → menu task `P1` → **Backup Task** → tải file `.zip` ở trang **Requests**.
   - **Giải nén file `.zip` ở một thư mục NGOÀI repo** (ví dụ `~/Downloads/p1_export/`), lấy duy nhất tệp `annotations.json`.
   - Copy `annotations.json` vào **2 nơi**:
     1. `nop_bai/p1/<STT>.json` (bản dùng để ghép & sửa sau kiểm chéo)
     2. `nop_bai/p1/goc/<STT>.json` (**bản gốc cá nhân — KHÔNG BAO GIỜ SỬA LẠI**)
   - `git pull --rebase`, add đúng 2 tệp trên, commit và push trước phút 110.

#### Sản phẩm đầu ra
- Đủ 5 cặp tệp: `nop_bai/p1/1.json..5.json` và `nop_bai/p1/goc/1.json..5.json` đã có trên repo nhóm.

#### Tin nhắn mẫu

**Tin nhắn 3A — Hưng → Cả nhóm (nhắc mốc ở phút 95):**
> Nhắc mốc phút 95: Còn 15 phút nữa hết giờ gán Phase 1 (110p). Mọi người rà nhanh lại frame gối của mình (`3, 7, 11, 16`), nhớ:
> 1. Bấm `Ctrl+S` / `Cmd+S` trước khi Backup Task.
> 2. **Giải nén `.zip` ở thư mục NGOÀI repo**, chỉ copy `annotations.json` vào `nop_bai/p1/<STT>.json` VÀ `nop_bai/p1/goc/<STT>.json`.
> 3. Commit & push trước phút 110 để Hưng ghép lần 1 và cả nhóm kiểm chéo nhé!

**Tin nhắn 3B — Từng thành viên → Hưng & Người kiểm chéo của mình (phút 105–110):**
> `[Tên - STT X]` đã push xong `nop_bai/p1/[X].json` và `nop_bai/p1/goc/[X].json` (khúc `[a–b]`).
> `@[Tên người kiểm chéo mình]` có thể mở kiểm chéo khúc của mình rồi nhé. Lưu ý nhỏ trong khúc mình có ca `[ghi chú nhanh nếu có vật khuất/khó]` ở frame `[f]`.

---

### Bước 4 · Phút 110–130 (CP3b): Kiểm chéo vòng tròn, Ghép Phase 1, Xử lý bất đồng & Push mốc `Phase 1`

#### Ý nghĩa
Đây là chốt chặn chất lượng cho **30 điểm nhóm `C1`** và một phần **10 điểm quy trình `C5`**. Kiểm chéo phát hiện khối thiếu/thừa, sai lớp, lơ lửng, ngược hướng trong từng khúc; chạy `tools/ghep.py` tự động quét mọi sai lệch tại **4 frame gối (`3, 7, 11, 16`)** (chỉ 1 người gán, khác lớp, kích thước lệch >15%, hướng lệch >15°). Khóa commit `Phase 1` đúng hạn giúp nhóm không bị phạt mốc thời gian.

#### Việc cần làm
1. **Hưng chạy ghép Phase 1 lần 1 (phút 110):**
   - `git pull` nhận đủ `1.json` → `5.json`, chạy lệnh ghép:
     ```bash
     python3 tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json nop_bai/p1/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
     ```
     *(Windows thay `python3` bằng `python`)*
   - **Ghi lại ngay số dòng bất đồng ban đầu & loại lỗi nhiều nhất** trong `khac_biet_p1.csv` gửi cho **Việt** (để điền bảng Mục 3 của `group_report.md` — vì lần ghép sau sẽ ghi đè file này!).
   - Gửi nội dung `khac_biet_p1.csv` cho **Ánh** và cả nhóm.
2. **Kiểm chéo vòng tròn & Rà frame gối (phút 112–120):**
   - Mỗi người chạy lệnh ghép trên máy (hoặc nhập `nhom_p1.zip` / tệp `.json` của người cần kiểm) để soi khúc của người kế tiếp:
     - **Hưng** kiểm khúc của **Tâm** (`3–7`)
     - **Tâm** kiểm khúc của **Tài** (`7–11`)
     - **Tài** kiểm khúc của **Ánh** (`11–16`)
     - **Ánh** kiểm khúc của **Việt** (`16–24`) + trực tiếp theo dõi các dòng lỗi kích thước (>15%) / hướng (>15°) trong `khac_biet_p1.csv`
     - **Việt** kiểm khúc của **Hưng** (`0–3`)
   - Mọi lỗi phát hiện gửi ngay cho **Chủ khúc** và **Ánh** để ghi vào `KIEM_CHEO.md` (Phase, Người kiểm → chủ khúc, Frame, Vật, Vấn đề, Đã sửa).
3. **Sửa lỗi và cập nhật (phút 120–125):**
   - Chủ khúc tự sửa trong task `P1` trên CVAT, Backup lại, giải nén ngoài repo và **chỉ ghi đè `nop_bai/p1/<STT>.json`** (**tuyệt đối không đụng vào `nop_bai/p1/goc/<STT>.json`**).
   - Các cặp frame gối (`Hưng–Tâm` f.3, `Tâm–Tài` f.7, `Tài–Ánh` f.11, `Ánh–Việt` f.16) thống nhất sửa sạch lỗi trong `khac_biet_p1.csv`. Nếu bất đồng → gọi **Tâm** chốt và ghi `QUYET_DINH.md`.
   - Push bản đã sửa lên repo, báo **Ánh** đánh dấu `Đã sửa` vào `KIEM_CHEO.md`.
4. **Hưng ghép lại, tự kiểm và push mốc `Phase 1` (phút 125–130):**
   - `git pull`, chạy lại lệnh `tools/ghep.py` ở trên → xác nhận `khac_biet_p1.csv` còn **0 dòng** (hoặc ghi rõ số dòng sau xử lý gửi **Việt**).
   - Chép `nhom_p1.json` thành **`nop_bai/p1/nhom.json`** (nhớ đúng tên `nhom.json`, không để `nhom_p1.json`).
   - Chạy kiểm tra:
     ```bash
     python3 tools/kiem_tra.py --phase 1 --so-nguoi 5
     ```
   - Chạy `git status --short` đảm bảo **không** có `.zip` ngoài `cvat/`, không có `khac_biet_p1.csv`, `nhom_p1.json` hay thư mục `data/pointcloud/`.
   - Commit và push **trước phút 130**:
     ```bash
     git add TEAM.md QUYET_DINH.md KIEM_CHEO.md nop_bai/p1
     git commit -m "Phase 1"
     git push
     ```
5. **Phút 130–140:** Nghỉ giải lao 10 phút. **Không chỉnh sửa `nop_bai/p1/` nữa.**

#### Sản phẩm đầu ra
- Commit `Phase 1` đã push trước phút 130 đạt `0 lỗi` trên `kiem_tra.py --phase 1 --so-nguoi 5`.
- Số liệu bất đồng Phase 1 trước/sau đã chuyển cho Việt.

#### Tin nhắn mẫu

**Tin nhắn 4A — Hưng → Việt, Ánh & Cả nhóm (phút 111, ngay sau lần ghép 1):**
> Mình vừa ghép Phase 1 lần 1 xong: tổng `[N]` khối, phát hiện **`[M]` dòng bất đồng** trong `khac_biet_p1.csv`.
> - `@Việt` lưu lại số liệu ban đầu cho `group_report.md`: **Phase 1 ban đầu = `[M]` dòng**, lỗi nhiều nhất là `[VD: kích thước lệch >15% / chỉ 1 người gán]`.
> - `@Ánh` phụ trách bám sát các cặp sửa lỗi dưới đây nhé:
>   - Frame 3 (`Hưng – Tâm`): `[tóm tắt dòng lỗi]`
>   - Frame 7 (`Tâm – Tài`): `[tóm tắt dòng lỗi]`
>   - Frame 11 (`Tài – Ánh`): `[tóm tắt dòng lỗi]`
>   - Frame 16 (`Ánh – Việt`): `[tóm tắt dòng lỗi]`
> Mọi người vừa kiểm chéo theo vòng tròn vừa xử lý các dòng lỗi trên rồi đẩy lại `nop_bai/p1/<STT>.json` trước phút 124 nhé (NHỚ KHÔNG SỬA `goc/`).

**Tin nhắn 4B — Người kiểm chéo → Chủ khúc & Ánh (phút 118):**
> `@[Tên chủ khúc]` `@Ánh` (ghi `KIEM_CHEO.md`) — Kết quả kiểm chéo Phase 1 (`[Người kiểm] → [Chủ khúc]`):
> 1. Frame `[f]` | `[Lớp + vị trí vật]` | Vấn đề: `[VD: đáy box lơ lửng ~0.3m / ngược hướng đầu xe / thiếu 1 Pedestrian gần lề phải]`
> 2. Frame `[f]` | `[Lớp + vị trí vật]` | Vấn đề: `[...]`
> Bạn sửa trong CVAT rồi ghi đè `nop_bai/p1/[STT].json` giúp mình nhé (giữ nguyên `goc/`).

**Tin nhắn 4C — Phối hợp xử lý frame gối (mẫu cho 4 cặp kề nhau):**
> `@[Tên người kề bên]` ơi, ở frame gối `[3/7/11/16]` lỗi `[VD: kích thước lệch >15% ở xe Car màu bạc toạ độ x=..., y=...]`: bên mình đo kích thước `[D x R x C]`, hướng `[...]`. Thống nhất chỉnh theo chuẩn này để khớp nhau nhé!
> *(Nếu 2 bạn chưa thống nhất: `@Tâm` xem giúp bọn mình frame `[f]` vật `[mô tả]` để chốt vào `QUYET_DINH.md` với!)*

**Tin nhắn 4D — Hưng → Cả nhóm (phút 129, sau khi push mốc `Phase 1`):**
> ĐÃ CHỐT PHASE 1!
> - `khac_biet_p1.csv` sau sửa còn **`[0]` dòng** (`@Việt` ghi nhận số sau xử lý giúp mình nhé).
> - `tools/kiem_tra.py --phase 1 --so-nguoi 5` báo **ĐẠT Phase 1: 0 lỗi**.
> - Đã push commit `Phase 1` lên GitHub. Từ giờ **KHÔNG AI SỬA `nop_bai/p1/` NỮA**.
> Nhóm nghỉ 10 phút, đúng phút 140 quay lại chạy Phase 2 (Tracking) nhé!

---

### Bước 5 · Phút 140–200 (CP4a): Phase 2 — Dựng Track song song & Dây chuyền cấp `gid`

#### Ý nghĩa
Phase 2 quyết định **40% tổng điểm** (`C3` 30đ nhóm + `C4` 10đ cá nhân) và chất lượng `SO_ID.csv` (`C5`).
- **Mẹo tăng tốc quan trọng:** Nhiều nhóm mắc lỗi để STT 2–5 ngồi đợi STT 1 xong mới làm Phase 2 nên bị cháy giờ. Thực tế, **tất cả 5 người có thể gộp Track (`M`) song song ngay từ phút 140** trong khúc của mình! Chỉ có thao tác **điền `gid` vào `DETAILS`** mới cần truyền theo dây chuyền `STT 1 → 2 → 3 → 4 → 5`. Làm song song như vậy tiết kiệm ít nhất 25–30 phút.
- **Lưu ý kỹ thuật dễ mất điểm:**
  - Dùng phím **`M` (Merge)**, tuyệt đối **không dùng `G` (Group)**. Gộp nhầm dùng **`Alt+M` (Split)**.
  - Vật chỉ xuất hiện ở **1 frame duy nhất** trong khúc của bạn (ví dụ vật vừa xuất hiện/biến mất ngay tại frame gối): CVAT không Merge 1 khối thành Track được → giữ nguyên `CUBOID SHAPE`, vẫn mở `DETAILS` điền đúng `gid` chung của nhóm để `ghep.py` tự nối với Track của người kề bên!
  - Vật bị che khuất hoàn toàn (0 điểm) rồi hiện lại: gộp chung 1 Track và bật **`Occluded (Q)`** ở frame nội suy (không nhầm với thuộc tính `occlusion = 0/1/2`). Vật ra khỏi vùng 40 m / khung hình hẳn: bấm **`Outside (O)`** tại frame đầu tiên vật biến mất.
  - `gid` là số nguyên dương liên tiếp (`1`, `2`, `3`...), không thêm số 0 ở đầu (`01` là sai), không khoảng trắng, không chữ cái.

#### Việc cần làm
1. **Phút 140–145 (Cả 5 người tạo task `P2`):**
   - `git pull` bản commit `Phase 1`.
   - Tự chạy lại lệnh ghép Phase 1 trên máy mình để tạo lại `nhom_p1.zip` (do `.zip` không push lên Git):
     ```bash
     python3 tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json nop_bai/p1/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
     ```
   - Vào CVAT → **Tasks → + → Create from backup** → chọn `nhom_p1.zip` → đổi ngay tên task thành **`P2`**.
2. **Phút 145–165 (Cả 5 người làm SONG SONG trong khúc của mình):**
   - Trong khúc của mình, dùng `M` gộp toàn bộ khối của cùng một vật qua các frame thành **1 `CUBOID TRACK`** (chọn đủ mọi frame vật xuất hiện, đừng bỏ cách).
   - Đặt `Occluded (Q)` nếu vật bị che hẳn rồi hiện lại; đặt `Outside (O)` khi vật rời hẳn vùng gán.
   - *(Riêng **Việt** có thể tranh thủ phút 140–150 điền trước Mục 1–3 của `group_report.md` phần Phase 1 nếu dựng Track xong sớm.)*
3. **Phút 155–195 (Dây chuyền cấp `gid` & ghi `SO_ID.csv` — Tài điều phối chung):**
   - **Chặng 1 — Hưng (`0–3`, xong khoảng phút 160):** Cấp `gid` bắt đầu từ `1, 2, 3...` cho toàn bộ vật trong frame `0–3`. Ghi các dòng vào `SO_ID.csv` (hoặc gửi Tài nhập tập trung vào `SO_ID.csv` để tránh git conflict). Gửi **bảng `gid` có mặt tại frame 3** (gồm `gid`, lớp, mô tả màu/vị trí `x, y`) + **số `gid` lớn nhất đã dùng** cho **Tâm** và **Tài**.
   - **Chặng 2 — Tâm (`3–7`, xong khoảng phút 170):** Áp đúng `gid` đã nhận cho các vật có mặt tại frame 3; cấp tiếp số mới từ `max_gid + 1` cho vật mới xuất hiện ở frame `4–7`. Gửi bảng `gid` tại **frame 7** + `max_gid` + danh sách `gid` mới cấp cho **Tài**.
   - **Chặng 3 — Tài (`7–11`, xong khoảng phút 180):** Cập nhật `SO_ID.csv` (cả `frame_cuoi` cho vật kết thúc và dòng mới cho vật mới). Áp `gid` tại frame 7; cấp tiếp từ `max_gid + 1` cho vật mới ở `8–11`. Gửi bảng `gid` tại **frame 11** + `max_gid` cho **Ánh**.
   - **Chặng 4 — Ánh (`11–16`, xong khoảng phút 188):** Áp `gid` tại frame 11; cấp tiếp cho vật mới ở `12–16`. Gửi bảng `gid` tại **frame 16** + `max_gid` cho **Việt** và gửi danh sách vật mới/kết thúc cho **Tài** cập nhật `SO_ID.csv`.
   - **Chặng 5 — Việt (`16–24`, xong khoảng phút 196):** Áp `gid` tại frame 16; cấp tiếp cho vật mới ở `17–24`. Gửi danh sách vật mới & `frame_cuoi` cho **Tài** chốt `SO_ID.csv`.
4. **Kiểm tra màu & Xuất bản gốc `goc/` (trước phút 200):**
   - Mỗi người bật **Color by → Instance**, tua đi tua lại toàn bộ khúc của mình để chắc chắn không có xe nào tự nhiên đổi màu hoặc 2 xe bị gộp nhầm.
   - Bấm `Ctrl+S` / `Cmd+S`, **Backup Task** task `P2`, giải nén **ngoài repo**, copy `annotations.json` vào **cả 2 nơi**:
     1. `nop_bai/p2/<STT>.json`
     2. `nop_bai/p2/goc/<STT>.json` (**KHÔNG SỬA BẢN NÀY SAU ĐÂY**)
   - Commit và push lên repo nhóm. **Tài** commit & push `SO_ID.csv` đầy đủ.

#### Sản phẩm đầu ra
- Đủ 5 cặp tệp: `nop_bai/p2/1.json..5.json` và `nop_bai/p2/goc/1.json..5.json`.
- `SO_ID.csv` đủ 6 cột `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap` khớp toàn bộ vật từ frame 0 đến 24.

#### Tin nhắn mẫu

**Tin nhắn 5A — Hưng → Cả nhóm (phút 140, bắt đầu Phase 2):**
> Bắt đầu Phase 2 (140–200p) nhé mọi người!
> 1. `git pull`, chạy lại lệnh `ghep.py` Phase 1 (đủ 5 file) để sinh lại `nhom_p1.zip` trên máy rồi **Create from backup** → đổi tên task thành **`P2`**.
> 2. **Cả 5 người Merge Track (`M`) song song ngay trong khúc của mình**, đừng đợi `gid`! Nhớ: không dùng `G`, vật chỉ hiện 1 frame giữ nguyên `CUBOID SHAPE` rồi điền `gid` sau.
> 3. Mình sẽ điền `gid` khúc `0–3` trước và bàn giao frame 3 cho `@Tâm` vào phút 160. Mọi người gửi danh sách `gid` mới cấp cho `@Tài` gom 1 đầu mối vào `SO_ID.csv` cho khỏi conflict Git nhé!

**Tin nhắn 5B-1 — Hưng (STT 1) → Tâm (STT 2) & Tài (Giữ sổ ID) (khoảng phút 160):**
> `@Tâm` `@Tài` — Bàn giao `gid` tại **frame gối 3** (khúc `0–3` đã cấp từ `gid = 1` đến **`[max_1]`**):
> - Các vật **còn xuất hiện tại frame 3** (`@Tâm` điền đúng `gid` này):
>   - `gid 1` | `[Car]` | `[mô tả màu/vị trí, x=..., y=...]` | frame đầu `0`
>   - `gid 2` | `[...]` | `[...]` | frame đầu `[...]`
> - Các vật **đã kết thúc trước frame 3** (`@Tài` chốt `frame_cuoi` vào `SO_ID.csv`):
>   - `gid [k]` | `[...]` | frame `[dau–cuoi]`
> `@Tâm` cấp số mới từ **`[max_1 + 1]`** trở đi nhé!

**Tin nhắn 5B-2 — Tâm (STT 2) → Tài (STT 3 & Giữ sổ ID) (khoảng phút 170):**
> `@Tài` — Bàn giao `gid` tại **frame gối 7** (khúc `3–7` đã cấp mới từ `[max_1 + 1]` đến **`[max_2]`**):
> - Vật **còn xuất hiện tại frame 7**:
>   - `gid [...]` | `[Lớp]` | `[mô tả màu/vị trí, x=..., y=...]`
> - Vật mới xuất hiện trong khúc `3–7` (để ghi `SO_ID.csv`):
>   - `gid [...]` | `[Lớp]` | `[mô tả]` | frame đầu `[...]` | người cấp `2`
> - Vật đã biến mất trước frame 7: `gid [...]` (frame cuối `[...]`).
> `@Tài` cấp số mới từ **`[max_2 + 1]`** trở đi nhé!

**Tin nhắn 5B-3 — Tài (STT 3) → Ánh (STT 4) (khoảng phút 180):**
> `@Ánh` — Bàn giao `gid` tại **frame gối 11** (khúc `7–11` đã cấp mới đến **`[max_3]`**, mình đã cập nhật `SO_ID.csv` đến đây):
> - Vật **còn xuất hiện tại frame 11** (`@Ánh` điền đúng `gid` này):
>   - `gid [...]` | `[Lớp]` | `[mô tả màu/vị trí, x=..., y=...]`
> `@Ánh` cấp số mới từ **`[max_3 + 1]`** trở đi rồi báo lại mình cập nhật `SO_ID.csv` nhé!

**Tin nhắn 5B-4 — Ánh (STT 4) → Việt (STT 5) & Tài (Giữ sổ ID) (khoảng phút 188):**
> `@Việt` `@Tài` — Bàn giao `gid` tại **frame gối 16** (khúc `11–16` đã cấp mới từ `[max_3 + 1]` đến **`[max_4]`**):
> - Vật **còn xuất hiện tại frame 16** (`@Việt` điền đúng `gid` này):
>   - `gid [...]` | `[Lớp]` | `[mô tả màu/vị trí, x=..., y=...]`
> - Danh sách vật mới / kết thúc trong khúc `11–16` để `@Tài` cập nhật `SO_ID.csv`: `[liệt kê gid, lớp, mô tả, frame_dau, frame_cuoi, nguoi_cap=4]`.
> `@Việt` cấp số mới từ **`[max_4 + 1]`** trở đi nhé!

**Tin nhắn 5B-5 — Việt (STT 5) → Tài & Hưng (khoảng phút 196):**
> `@Tài` `@Hưng` — Mình đã điền xong `gid` khúc `16–24` (cấp mới từ `[max_4 + 1]` đến **`[max_5]`**), bật **Color by → Instance** kiểm ổn, đã push `nop_bai/p2/5.json` và `nop_bai/p2/goc/5.json`.
> Gửi `@Tài` danh sách vật mới & `frame_cuoi` khúc `16–24` để chốt `SO_ID.csv`: `[liệt kê]`.

---

### Bước 6 · Phút 200–225 (CP4b): Ghép Phase 2 (`--track`), Rà chỗ nối & Kiểm chéo ID

#### Ý nghĩa
Đây là bước ghép 5 khúc rời thành **một chuỗi tracking 25 frame liền mạch** (`nop_bai/p2/nhom.json`) — nơi chấm **30 điểm nhóm `C3`**. Lệnh `ghep.py --track` sẽ tự động phát hiện 4 lỗi chí mạng: `thiếu gid`, `khác gid` tại frame nối, `một gid cho hai khối` (trùng ID trên cùng frame), `một gid có nhiều lớp` (đổi lớp giữa chừng). Sau khi sửa sạch CSV, cả nhóm bắt buộc phải **mở `nhom_p2.zip` trên CVAT ở chế độ Color by → Instance và tua mắt thường qua đủ 25 frame** để bắt các lỗi đổi màu / vỡ Track mà CSV không cảnh báo.

#### Việc cần làm
1. **Hưng chạy ghép Phase 2 lần 1 (phút 200):**
   - `git pull` đủ `nop_bai/p2/1.json` → `5.json` và `SO_ID.csv`.
   - Chạy lệnh ghép với cờ **`--track`**:
     ```bash
     python3 tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json nop_bai/p2/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track
     ```
   - **Ghi ngay số dòng bất đồng ban đầu & loại lỗi gặp nhiều nhất** trong `khac_biet_p2.csv` gửi cho **Việt** (điền `group_report.md`).
   - Gửi danh sách lỗi trong `khac_biet_p2.csv` cho cả nhóm, đặc biệt **Tài** và **Ánh**.
2. **Xử lý lỗi & Kiểm chéo Phase 2 (phút 203–215):**
   - Ai bị báo lỗi `thiếu gid`, `khác gid`, `một gid cho hai khối`, `một gid có nhiều lớp` tự sửa trong task `P2`, xuất lại và **chỉ ghi đè `nop_bai/p2/<STT>.json`** (**giữ nguyên `nop_bai/p2/goc/<STT>.json`**).
   - Đồng thời kiểm chéo nhanh theo vòng tròn (kiểm `Occluded (Q)`, `Outside (O)`, không tách/tráo ID trong khúc) và ghi biên bản Phase 2 vào `KIEM_CHEO.md` (Ánh tổng hợp).
   - **Tài** rà lại `SO_ID.csv` bảo đảm mọi `gid` tồn tại trong bản ghép đều có mặt đúng cột `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap` (không thiếu dòng, không thừa `gid` ảo).
3. **Ghép lại & Tua trực quan 25 frame (phút 215–225):**
   - **Hưng** `git pull`, chạy lại lệnh `ghep.py --track`, xác nhận `khac_biet_p2.csv` còn **0 dòng** lỗi (gửi số sau xử lý cho **Việt**).
   - **Ánh** và **Hưng** (và **Tài**) mở `nhom_p2.zip` trong CVAT (Create from backup → đặt tên `P2-CHECK`), bật **Color by → Instance**, tua chậm từng frame từ `0 → 24`, soi cực kỹ tại **4 điểm nối: frame `2→3→4`, `6→7→8`, `10→11→12`, `15→16→17`**.
   - Nếu thấy bất kỳ vật nào đổi màu đột ngột qua điểm nối → sửa ngay ở `nop_bai/p2/<STT>.json` và ghép lại.
   - Khi đã sạch lỗi 100%, **Hưng** chép `nhom_p2.json` thành **`nop_bai/p2/nhom.json`** và push.

#### Sản phẩm đầu ra
- `nop_bai/p2/nhom.json` sạch lỗi (`0` dòng lỗi `gid` trong `khac_biet_p2.csv`, mỗi vật giữ đúng 1 màu suốt chuỗi).
- `SO_ID.csv` và `KIEM_CHEO.md` (cả Phase 1 & Phase 2) hoàn chỉnh.

#### Tin nhắn mẫu

**Tin nhắn 6A — Hưng → Việt, Tài, Ánh & Cả nhóm (phút 201, ngay sau lần ghép Phase 2 đầu tiên):**
> Ghép Phase 2 (`--track`) lần 1 xong: tổng `[T]` Track, phát hiện **`[K]` dòng cần xử lý** trong `khac_biet_p2.csv`.
> - `@Việt` lưu số liệu ban đầu cho `group_report.md`: **Phase 2 ban đầu = `[K]` dòng**, lỗi nhiều nhất là `[VD: khác gid ở frame gối / thiếu gid ở vật 1-frame]`.
> - Danh sách cần sửa ngay (chỉ ghi đè `nop_bai/p2/<STT>.json`, **KHÔNG SỬA `goc/`**):
>   - `[Người A / B]` | Frame `[f]` | Lỗi: `[VD: khác gid 5 / 8]`
>   - `[Người C]` | Frame `[f]` | Lỗi: `[VD: thiếu gid]`
> Mọi người sửa và push lại trước phút 214 để mình ghép lần 2 và cùng tua kiểm tra màu nhé!

**Tin nhắn 6B — Ánh & Tài → Cả nhóm (phút 222, sau khi tua trực quan `nhom_p2.zip`):**
> `@Hưng` và cả nhóm: Mình đã mở `nhom_p2.zip` với **Color by → Instance** và tua đủ 25 frame (soi kỹ các điểm nối `3, 7, 11, 16`):
> - Trạng thái Track & màu: `[OK 100%, không vật nào đổi màu / vỡ Track qua điểm nối]`.
> - `KIEM_CHEO.md`: đã cập nhật đủ lỗi Phase 1 + Phase 2 và trạng thái `Đã sửa`.
> - `@Tài` xác nhận `SO_ID.csv`: khớp đủ `[T]` `gid`, đúng tiêu đề 6 cột, đã push.
> `@Hưng` có thể chốt `nop_bai/p2/nhom.json` được rồi nhé!

**Tin nhắn 6C — Hưng → Cả nhóm (phút 225):**
> Đã chép `nhom_p2.json` → `nop_bai/p2/nhom.json` và push lên repo (`khac_biet_p2.csv` sau sửa còn **`0` dòng** — `@Việt` cập nhật bảng báo cáo nhé). Chuyển sang chặng cuối **phút 225–240**: hoàn thiện báo cáo & nộp LMS!

---

### Bước 7 · Phút 225–240 (CP5): Báo cáo nhóm & cá nhân, Tự kiểm `kiem_tra.py`, Push cuối & Nộp LMS

#### Ý nghĩa
Hoàn thiện hồ sơ đánh giá bắt buộc cho `C5` (10 điểm quy trình) và điều kiện đủ để không bị mất điểm cá nhân hoặc tính là chưa nộp. Script `tools/kiem_tra.py` kiểm tra rất chặt: còn sót dù chỉ 1 dấu `...` trong báo cáo, sai quy tắc đặt tên `<MSSV>_<HoTen>.md`, hay quên `--so-nguoi 5` đều sẽ báo **FAIL**.

#### Việc cần làm
1. **Phút 225–233 (Song song — báo cáo cá nhân & nhóm):**
   - **Cả 5 người** (mỗi người tự tạo tệp của mình từ mẫu `report/team/MSSV_HoTen.md`):
     - Tạo đúng tên `report/team/<MSSV>_<HoTen>.md` (**không dấu, không khoảng trắng**, ví dụ `report/team/2A202603087_PhamHuuHung.md`).
     - Điền đủ 5 mục, **xóa sạch `HoVaTen-MSSV` và mọi dấu `...`**.
     - Đồng thời điền phần đóng góp cá nhân của mình trong mục `## Cá nhân` của `TEAM.md` (hoặc gửi **Hưng** tổng hợp vào `TEAM.md` để khỏi conflict).
   - **Việt** hoàn thiện `report/team/group_report.md`:
     - Mục 1: Tên nhóm, số thành viên `5`.
     - Mục 2: Tóm tắt hiệu chỉnh frame 0 & 12 (lấy từ `QUYET_DINH.md` của Tâm).
     - Mục 3: Bảng số dòng bất đồng ban đầu vs sau xử lý & loại lỗi gặp nhiều nhất của cả Phase 1 và Phase 2 (lấy số từ Hưng).
     - Mục 4: **3 ca khó nhất** (lấy từ `QUYET_DINH.md` + góp ý nhóm: rõ frame, vật/`gid`, ý kiến khác nhau, cách chốt & lý do).
     - Mục 6: Đề xuất bổ sung guideline nếu làm lại.
     - Rà soát **xóa sạch mọi dấu `...`**.
2. **Phút 233–237 (Hưng tự kiểm và push bản cuối):**
   - `git pull` nhận đủ 5 báo cáo cá nhân + `group_report.md` + bộ sổ.
   - Xóa các tệp tạm ngoài danh mục nộp (hoặc kiểm tra chắc chắn không stage `.zip` tạo thêm, `nhom_p1.json`, `nhom_p2.json`, `khac_biet*.csv`, `data/pointcloud/`).
   - Chạy kiểm tra bắt buộc với `--so-nguoi 5`:
     ```bash
     python3 tools/kiem_tra.py --phase 2 --so-nguoi 5
     ```
   - Khi thấy **`ĐẠT Phase 2: 0 lỗi`**, kiểm tra `git status --short`, rồi commit & push bản nộp cuối (`Complete Phase 2 and reports`).
3. **Phút 237–240 (Cả 5 người kiểm ẩn danh & tự nộp LMS — Việt đôn đốc chốt 5/5):**
   - Mở URL repo nhóm trong **cửa sổ ẩn danh (Incognito)** xác nhận mở được không cần đăng nhập GitHub, đủ `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `nop_bai/p1/`, `nop_bai/p2/`, `report/team/` (đủ 6 file: `group_report.md` + 5 file cá nhân).
   - **Từng thành viên (Hưng, Tâm, Tài, Ánh, Việt)** tự dán URL repo fork công khai lên **LMS** bằng tài khoản cá nhân trước deadline (`23h59 GMT+7` cùng ngày nếu ca sáng; `11h59 GMT+7` hôm sau nếu ca chiều/tối; hoặc theo hạn Coach công bố).

#### Sản phẩm đầu ra
- `tools/kiem_tra.py --phase 2 --so-nguoi 5` đạt **`0 lỗi`**.
- Repo public đầy đủ, không dính file rác; 5/5 thành viên đã nộp link lên LMS.

#### Tin nhắn mẫu

**Tin nhắn 7A — Việt → Cả nhóm (phút 225):**
> Mọi người dành 8 phút hoàn thiện phần báo cáo nhé:
> 1. Mỗi người copy `report/team/MSSV_HoTen.md` thành `report/team/<MSSV>_<HoTen>.md` (**không dấu, không khoảng trắng**), điền đủ 5 mục và **xóa hết dấu `...` + chữ `HoVaTen-MSSV`** (để không bị `kiem_tra.py` báo lỗi).
> 2. Nhắn giúp mình 1 ca khó nhất bạn gặp (Frame, vật/`gid`, lý do khó, cách chốt) để mình ghép đủ **3 ca khó nhất** vào `report/team/group_report.md`.
> 3. Push báo cáo cá nhân lên trước phút 233 để `@Hưng` chạy `kiem_tra.py` chốt bài nhé!

**Tin nhắn 7B — Hưng → Cả nhóm (phút 237, sau khi push bản cuối đạt 0 lỗi):**
> ĐÃ HOÀN TẤT & PUSH BẢN NỘP CUỐI!
> - `python3 tools/kiem_tra.py --phase 2 --so-nguoi 5` → **ĐẠT Phase 2: 0 lỗi**.
> - Đã kiểm tra `git status` sạch, không dính `.zip` hay dữ liệu giải nén CVAT.
> - Link repo nhóm (đã test mở cửa sổ ẩn danh OK): `[DÁN URL REPO PUBLIC]`
> **QUAN TRỌNG:** Cả 5 người (Hưng, Tâm, Tài, Ánh, Việt) **TỰ DÁN LINK NÀY LÊN LMS BẰNG TÀI KHOẢN CÁ NHÂN** ngay bây giờ rồi thả tin nhắn xác nhận lên nhóm để `@Việt` điểm danh đủ 5/5 nhé!

**Tin nhắn 7C — Từng thành viên → Nhóm (chốt hoàn thành):**
> `[Tên]` đã test link ẩn danh OK và đã nộp link repo lên LMS thành công! (Đính kèm ảnh chụp màn hình đã nộp).

---

## 3. Phụ lục: Bộ lệnh chuẩn cho nhóm 5 người (copy chạy nhanh)

> **Lưu ý:** macOS / Linux dùng `python3`, Windows (PowerShell / CMD) đổi thành `python`.

### Ghép Phase 1 (truyền đủ 5 tệp `1.json` → `5.json`)
```bash
python3 tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json nop_bai/p1/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
```

### Chép bản ghép & Tự kiểm Phase 1 (trước phút 130)
```bash
cp nhom_p1.json nop_bai/p1/nhom.json
python3 tools/kiem_tra.py --phase 1 --so-nguoi 5
git status --short
git add TEAM.md QUYET_DINH.md KIEM_CHEO.md nop_bai/p1
git commit -m "Phase 1"
git push
```

### Ghép Phase 2 (thêm `--track`, truyền đủ 5 tệp)
```bash
python3 tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json nop_bai/p2/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track
```

### Chép bản ghép & Tự kiểm cuối Phase 2 (phút 225–240)
```bash
cp nhom_p2.json nop_bai/p2/nhom.json
python3 tools/kiem_tra.py --phase 2 --so-nguoi 5
git status --short
git add TEAM.md QUYET_DINH.md SO_ID.csv KIEM_CHEO.md nop_bai/p2 report/team
git commit -m "Complete Day 26 Phase 2 and reports"
git push
```
