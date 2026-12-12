# Báo cáo cá nhân — NguyenThiThuyAn-2A202603094

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thị Thúy An
- MSSV: 2A202603094
- Email: 236198439+nguyenthithuyan091005-svg@users.noreply.github.com
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 9–15 (gối frame 9 với Loan, frame 15 với Quân)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`); kiểm chéo khúc của người 4 (Quân)

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 cho frame 9–15: 78 khối gồm Car, Van, Cyclist, Pedestrian.
- Kiểm chéo Phase 1 khúc frame 15–24 của Quân, ghi lỗi vào `KIEM_CHEO.md`.
- Đối chiếu frame gối 15 với Quân, đề xuất và ghi các quyết định E01–E05 vào `QUYET_DINH.md`.
- Tự kiểm C01–C03 trên ảnh camera và LiDAR theo yêu cầu của người giữ guideline (Loan).
- Giữ sổ ID cho Phase 2: chuẩn bị danh sách vật frame 9–24, cấp và đối chiếu `gid` trong `SO_ID.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và 12, phản hồi các câu hỏi hiệu chỉnh cho Loan. Tự kiểm C01–C03 bằng cách đếm điểm LiDAR từng cụm và đối chiếu ảnh camera:
  - C01, frame 0: 2 người sau xe đỗ, 29 điểm mỗi người, occlusion 2.
  - C02: người áo trắng đứng riêng, frame 0 có 53 điểm (occlusion 1), frame 12 có 104 điểm (occlusion 0).
  - C03: người sát mép phải ảnh; gán ở frame 11–12 với truncated = có, không gán ở frame 13. Cụm điểm bên cạnh nằm ngoài khung ảnh nên không gán.
- **Phase 1 (cuboid):** gán 78 khối trong frame 9–15 ở chế độ Shape, để trống `gid`. Bản gốc lưu ở `nop_bai/p1/goc/3.json`.
- **Kiểm chéo & sửa lỗi:**
  - So frame gối 15 với Quân bằng script, theo đúng tiêu chí của `tools/ghep.py`: tâm ≤ 2 m, kích thước lệch ≤ 15 %, hướng lệch ≤ 15°. Kết quả: 9/9 vật khớp, không thiếu vật, không khác lớp.
  - Đo kích thước thật trên point cloud để chốt các điểm lệch, ghi E01–E05: Van 4,61 × 2,10 × 2,00 (chiều dài đo ở frame 21); 3 Pedestrian ở frame 15; Car đậu xa 3,86 × 1,80 × 1,35 với `uncertain = có` ở các frame bị che.
  - Ghi 4 lỗi của khúc Quân vào `KIEM_CHEO.md`: thuộc tính Van ở frame 20 (occlusion 0, truncated có), kích thước Van frame 15–22, Pedestrian frame 15, kích thước và `uncertain` của Car đậu xa. Kiểm lại 2 lượt bản Quân gửi: lượt đầu còn sót `truncated` của Van (frame 20–22 bị mép ảnh cắt) và đáy Car xa frame 16 bị hở; lượt hai cả 4 lỗi đã sửa đúng, chuyển trạng thái "Đã sửa".
  - Tự sửa khúc của mình theo E01–E05 trong `nop_bai/p1/3.json`: 17 khối, gồm Van và Car xa ở frame 9–15 và 3 Pedestrian ở frame 15. Bản trong `goc/` giữ nguyên.
- **Phase 2 (tracking & `gid`):**
  - Nhận bảng `gid` frame 9 của Loan, đối chiếu với 12 vật của tôi ở frame 9 (12/12 khớp, tâm lệch ≤ 0,4 m) và với Track Phase 2 của Khánh. Lập `SO_ID.csv` cho cả chuỗi: 17 `gid` (1–3, 6–19), mỗi dòng có lớp, mô tả, frame đầu/cuối, người cấp; cấp số mới 19 cho Car đậu xa bên trái (chưa ai gán ở frame 0–9); giữ `gid` 11 của Khánh cho người áo trắng đứng riêng (C02) dù khúc frame 5–9 không có khối.
  - Gộp khúc frame 9–15 thành 13 Track và 2 khối 1 frame (`gid` 9, 18 ở frame 9) từ chính các khối Phase 1 trong `nop_bai/p1/nhom.json`, bằng script nối khối cùng lớp gần nhau nhất giữa các frame liên tiếp; đặt Outside ở frame ngay sau khi vật rời vùng gán (gid 8 ở f11, gid 7 ở f13, gid 1 và 2 ở f14). Kiểm từng cặp dễ đổi ID: cặp 6/16 và nhóm 12/14/13 không đổi chỗ từ frame 9 đến 15.
  - Bản gốc `nop_bai/p2/goc/3.json` giữ nguyên kích thước Phase 1. Bản `nop_bai/p2/3.json` đặt kích thước cố định theo Track (guideline): Van 4,61 × 2,10 × 2,00 (E01), Car đậu xa 3,86 × 1,80 × 1,35 (E05), Car gid 3 3,92 × 1,80 × 1,71 (sửa f10–11 đang dài 5,00 m), Car gid 2 3,48 × 1,72 × 1,40, Cyclist 2,03 × 0,68 × 1,66; Pedestrian giữ cao cố định, dài/rộng dao động tối đa 0,2 m quanh giá trị chuẩn, chiều dài ở frame 15 đúng E02–E04. Frame 9 (khối của Loan) giữ nguyên.
  - Chạy thử `tools/ghep.py --track`: khúc frame 9–15 không có lỗi thiếu `gid`, một `gid` cho hai khối hay một `gid` nhiều lớp. Sau khi Khánh góp ý, đo lại từng khối người đi bộ theo đám điểm dọc hướng đi và nới 4 khối đang ngắn hơn vật (gid 11 f15 0,70 → 0,80; gid 12 f13; gid 16 f12, f14), dao động dài trong mỗi Track vẫn ≤ 0,2 m. Ở frame gối 15 còn 1 chỗ lệch kích thước với Quân (gid 11: Quân dài 1,03 m, An 0,80 m, đám điểm thân người khoảng 0,6–0,8 m).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `QUYET_DINH.md` (E01–E05), `KIEM_CHEO.md` (An → Quân), `SO_ID.csv`
- Công cụ: script Python so sánh hai file annotations theo tiêu chí của `tools/ghep.py`, đếm và đo điểm LiDAR trong từng khối, cắt ảnh camera làm bằng chứng. Mọi kết luận đều được đối chiếu lại trên ảnh và point cloud.

## 5. Tự đánh giá và bài học rút ra

**Tự đánh giá**

- *Làm tốt:* gán đủ vật trong khúc frame 9–15; ở frame gối 15, 9/9 vật khớp với Quân, không thiếu vật, không khác lớp. Khi có bất đồng, tôi không chọn theo cảm tính mà đo lại trên đám điểm LiDAR và đối chiếu ảnh camera rồi mới chốt, nên các quyết định E01–E05 và các lỗi trong `KIEM_CHEO.md` đều có số liệu đi kèm. Tôi kiểm lại bản sửa của Quân đến khi cả 4 lỗi đạt.
- *Chưa tốt:* bản gốc của tôi còn sai kích thước ở các vật lớn và ở người đi bộ: Van dài 4,80–4,85 m (đúng 4,61 m), Car đậu xa 4,00 × 1,80 × 1,50 m (đúng 3,86 × 1,80 × 1,35 m), 3 Pedestrian ở frame 15 dài 0,81–0,91 m (đúng 0,66–0,80 m). Tổng cộng phải sửa 17 khối. Nguyên nhân là tôi kéo khối theo từng frame thay vì chốt kích thước từ frame thấy vật rõ nhất, còn với người đi bộ, đám điểm ở khoảng cách đó khá thưa và không rõ hình nên khó ước lượng kích thước, nên tôi để khối dài dư ra. Sau khi đo lại chiều dài đám điểm và chốt theo E02–E04 thì khối mới khít.
- Lúc đầu tôi ghi nhầm trái/phải khi mô tả vị trí vật (trong point cloud, y > 0 là bên trái xe), phải sửa lại sổ và báo lại cho Quân.

**Bài học rút ra**

- Kích thước của cùng một vật phải thống nhất giữa các frame và giữa hai người ở frame gối. Nên chốt từ frame thấy rõ nhất ngay từ đầu, để Phase 2 không vỡ quy tắc "kích thước Track không đổi".
- Với vật nhỏ, ít điểm như người đi bộ, nên đo đám điểm ở frame có nhiều điểm nhất (hoặc xem nhiều góc nhìn) rồi dùng kích thước đó, thay vì ước lượng trên một frame điểm thưa.
- Khi rút ngắn khối, giữ đầu xe và chỉ rút đuôi, để tâm không lệch khỏi đám điểm; khi giảm chiều cao phải hạ tâm theo để đáy vẫn chạm đường.
- `truncated` và `occlusion` phải xem trên ảnh camera từng frame: một vật chạy lại gần có thể bắt đầu bị mép ảnh cắt từ một frame nào đó và bị cắt ở tất cả các frame sau.
- Point cloud của bài dùng tọa độ cố định (xe ghi hình chạy tới), nên khoảng cách 40 m phải tính từ vị trí xe ở từng frame (D02).
- Ở frame gối, bản ghép lấy khối của người trước, nên người trước phải sửa cả những lỗi mà người sau đã gán đúng.
- Kiểm chéo cần ghi lỗi cụ thể (frame, vật, giá trị sai, giá trị đúng, căn cứ) và kiểm lại bản sửa; một lỗi chỉ đóng khi đã xác nhận trên file mới.
