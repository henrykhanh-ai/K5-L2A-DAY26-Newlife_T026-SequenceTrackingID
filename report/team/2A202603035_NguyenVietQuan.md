# Báo cáo cá nhân — NguyenVietQuan-2A202603035

## 1. Thông tin thành viên

- Họ tên: Nguyễn Việt Quân
- MSSV: 2A202603035
- Email: 120767552+JakeNguyen99@users.noreply.github.com
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: QC (kiêm viết báo cáo nhóm & giữ `KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh độc lập frame 0 và frame 12 để thống nhất quy ước nhóm (`QUYET_DINH.md`).
- Gán tay 100% cuboid 3D cho các đối tượng trong khúc frame 15–24 (Phase 1) và gộp Track / gán `gid` (Phase 2).
- Kiểm chéo khúc frame 0–4 của thành viên 1 (Nguyễn Duy Khánh), tổng hợp vào `KIEM_CHEO.md`.
- Chỉnh sửa các lỗi do thành viên 3 (Nguyễn Thị Thúy An) phát hiện ở khúc 15–24.
- Phụ trách tổng hợp và viết báo cáo nhóm (`report/team/group_report.md`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tự gán độc lập frame 0 và frame 12, đối chiếu các ca bất đồng (trong đó có C03 ở frame 12: thống nhất Pedestrian, `truncated = có`, `occlusion = 0`) để nhóm chốt quy ước trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Gán tay toàn bộ đối tượng trong khúc frame 15–24 (bao gồm frame gối 15), lưu bản gốc tại `nop_bai/p1/goc/4.json`.
- **Kiểm chéo & sửa lỗi:**
  - Tiếp nhận và sửa đủ 4 lỗi từ An (Van f20–22 `truncated = có`, f19 giữ `không`; đồng bộ kích thước Van f15–22 theo `4,61 × 2,10 × 2,00`; sửa chiều dài Pedestrian f15 còn `0,80 m`; đồng bộ Car đậu xa f15, 16, 21–24 theo `3,86 × 1,80 × 1,35`, hạ tâm Car f16 chạm mặt đường và đặt `uncertain = có` ở f15, 16, 21), lưu bản sửa tại `nop_bai/p1/4.json`.
  - Kiểm chéo khúc 0–4 của anh Khánh, ghi nhận 6 lỗi cụ thể vào `KIEM_CHEO.md` (Pedestrian lơ lửng f0, 1, 3; Car dài 5,75 m ở f0; bật cờ `Q` sai giai đoạn; Cyclist kích thước không đều; Pedestrian cao 1,34 m ở f3; Van lệch kích thước chuẩn ở f2–4).
- **Phase 2 (tracking & `gid`):** Trong khúc frame 15–24, tự chỉnh thủ công kích thước và keyframe cho Pedestrian gid 12 (dài 0,66 m) và gid 16 (dài 0,72 m) theo kết quả kiểm chéo với An.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json` *(cập nhật sau Phase 2)*
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json` *(cập nhật sau Phase 2)*
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- **Ca khó nhất:** Căn kích thước đồng nhất giữa các frame kết hợp hạ đáy cuboid chạm đúng mặt đường (đặc biệt với Van đang di chuyển và Car đậu xa ít điểm LiDAR, bị che khuất).
- **Bài học rút ra:** Cần giữ cố định kích thước chuẩn theo từng vật xuyên suốt chuỗi frame, kiểm tra đồng thời cả khung nhìn Top và Side để tránh hộp bị lơ lửng, và chú ý cập nhật lại thuộc tính (`truncated`, `uncertain`) khi điều chỉnh hoặc tạo lại khối.
- **Hỗ trợ từ công cụ AI:** AI hỗ trợ soạn văn bản và nhập các giá trị gid do Quân cung cấp vào CVAT theo yêu cầu; Quân trực tiếp tạo và chỉnh hình học cuboid bằng tay. AI không tạo hoặc chỉnh hình học cuboid.
