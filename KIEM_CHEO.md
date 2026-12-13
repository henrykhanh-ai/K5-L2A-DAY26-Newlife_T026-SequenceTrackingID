# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | An ↔ Quân | 9–22 | Van phía trước lệch trái (E01) | Kích thước lệch; chốt 4,61 × 2,10 × 2,00 m. An sửa f9–15; Quân sửa f15–22 (nguồn: E01_E05 của An) | An: đã sửa ở bản 6c160949, chưa có trong p1/3.json (commit 0ade7c6). Quân: đã sửa trong bản `cf511199` (An kiểm lại) |
| 1 | An ↔ Quân | 15 | Pedestrian trái phía ngoài (E02) | Dài An 0,91 / Quân 0,72; chốt 0,72 (nguồn: E01_E05 của An) | An: đã sửa ở bản 6c160949, chưa có trong p1/3.json (commit 0ade7c6) |
| 1 | An ↔ Quân | 15 | Pedestrian phải gần tim đường (E03) | Dài An 0,81 / Quân 0,66; chốt 0,66 (nguồn: E01_E05 của An) | An: đã sửa ở bản 6c160949, chưa có trong p1/3.json (commit 0ade7c6) |
| 1 | An ↔ Quân | 15 | Pedestrian phải ngoài cùng (E04) | Dài An 0,91 / Quân 1,07; chốt 0,80 (nguồn: E01_E05 của An) | An: đã sửa ở bản 6c160949, chưa có trong p1/3.json (commit 0ade7c6). Quân: đã sửa trong bản `cf511199` (An kiểm lại) |
| 1 | An ↔ Quân | 9–24 | Car đậu xa bên trái (E05) | Kích thước và uncertain lệch; chốt 3,86 × 1,80 × 1,35, uncertain = có ở f9–21 (nguồn: E01_E05 của An) | An: đã sửa ở bản 6c160949, chưa có trong p1/3.json (commit 0ade7c6). Quân: đã sửa trong bản `cf511199` (An kiểm lại) |
| 1 | An → Quân | — | 4 lỗi An ghi cho Quân | Quân đã sửa 3/4, chưa rõ từng lỗi (nguồn: An báo, Loan chuyển) | An kiểm lại bản `cf511199` (= `nop_bai/p1/4.json` commit Phase 1): đủ 4 lỗi đã sửa — thuộc tính Van f20, kích thước Van f15–22 (4,61 × 2,10 × 2,00), Pedestrian f15 dài 0,80, Car đậu xa 3,86 × 1,80 × 1,35 và `uncertain` = có ở f15, 16, 21 |
| 1 | An → Quân | 20–22 | Van | truncated phải là có (nguồn: An báo, Loan chuyển) | Đã sửa trong bản `cf511199` (An kiểm lại): f20–22 `truncated = có`, f19 `không` |
| 1 | Loan → An | 9 (gối) | Đối chiếu bản Loan và An | Bản 6c160949: xem kích thước, yaw, C04, C05; không ghi nhận lỗi cần sửa thêm (Loan tự kiểm trên CVAT) | Không yêu cầu sửa thêm |
| 1 | Loan → An | 9–15 | Toàn bộ khối trong khúc | Bản 6c160949: xem camera và LiDAR, thiếu/thừa/trùng, class, điều kiện gán, độ ôm, đáy, thuộc tính, C03, E05, cao độ f14–15; không ghi nhận lỗi cần sửa thêm (Loan tự kiểm trên CVAT) | Không yêu cầu sửa thêm |
| 1 | Loan → An | 15 | Pedestrian, vật đứng sát, Van, Car đậu xa | Bản 6c160949: xem E01–E05 và các vật đứng sát nhau; không ghi nhận lỗi cần sửa thêm (Loan tự kiểm trên CVAT) | Không yêu cầu sửa thêm |
| 1 | Khánh → Loan | 5 | Pedestrian bên trái (x≈22,1, y≈8,0) | Khối lơ lửng: đáy z −1,48 m, các khối khác cùng frame khoảng −1,76 m | Chưa sửa trong p1 (Phase 1 đã khóa) |
| 1 | Khánh → Loan | 6 | Car gần (x≈16,0, y≈6,2) | Dài 4,20 m, lệch với 3,49–3,61 m của cùng xe ở các frame 5, 7, 8, 9 | Chưa sửa trong p1 (Phase 1 đã khóa) |
| 1 | Khánh → Loan | 4 (gối) | Pedestrian (x≈12,7, y≈−8,3) và Car (x≈40,2, y≈5,9) | Loan có gán, bản Khánh không có; Khánh xem lại: Loan đúng cả hai, bản Khánh thiếu 2 vật | Đã sửa ở Phase 2 (`nop_bai/p2/1.json`); p1 giữ nguyên vì đã khóa |
| 2 | Khánh → Loan | 5 | Pedestrian gid 6 (x≈22,1, y≈8,0) | Khối bị lơ lửng (Khánh báo) | Đã sửa: đáy z −1,48 → −1,66 m; chiều cao 1,53 → 1,77 m (commit 39778ac) |
| 2 | Khánh → Loan | 6 | Car gid 2 (x≈16,0) | Dài 4,20 m, các frame khác khoảng 3,5 m (Khánh báo) | Đã sửa trên CVAT: f4–9 thống nhất 3,49 × 1,65 × 1,49 m (commit 39778ac) |
| 2 | Nhóm (E01) → Loan | 4–9 | Van gid 15 | Kích thước chưa theo E01 | Đã sửa trên CVAT: 4,61 × 2,10 × 2,00 m ở f4–9 |
| 2 | An → Loan | 5–9 | Pedestrian C02, gid 11 | An báo Loan chưa gán | Chưa đủ bằng chứng LiDAR để kết luận; chưa sửa |
| 2 | An → Loan | 4–9 | Car đậu xa, gid 19 (x≈31,9, y≈6,3) | An báo Loan chưa gán | Chưa đủ bằng chứng LiDAR để kết luận; chưa sửa |
| 2 | An → Loan | 8–9 | Car gid 18 | An báo chỉ còn khoảng 5–6 điểm LiDAR | Chưa đủ bằng chứng LiDAR để kết luận; giữ nguyên |
| 2 | Loan tự rà → Loan | 4 | Pedestrian gid 9 | Khối f4 còn rời, chưa nối | Đã nối: một Track f4–9 (commit 39778ac) |
| 2 | Khánh → Loan | 4 (gối) | Pedestrian gid 10 (x≈12,7; y≈−8,3) và Car gid 18 (x≈40,1; y≈5,9) | Chỉ P2 Khánh gán hai vật tại frame gối | Nhóm chốt giữ gid 10 và 18 theo bản Khánh; frame 4 thuộc khúc Khánh. CSV còn báo chênh hiện diện vì bản Loan không có hai vật |
| P2 | Khánh → Loan | 4 | Cyclist gid 1 | Kích thước lệch: Khánh 1,287 × 0,851 × 1,802 m; Loan 1,800 × 0,700 × 1,700 m | Nhóm chốt theo thông số Loan (E06); Khánh đã cập nhật `p2/1.json`, ghép hiện không báo lệch kích thước |
| P2 | Khánh → Loan | 4 | Pedestrian gid 16 | Chiều cao lệch: Khánh 1,524 m; Loan 1,800 m | Nhóm chốt theo thông số Loan (E06); Khánh đã cập nhật `p2/1.json`, ghép hiện không báo lệch kích thước |
| P2 | Khánh → Loan | 4 | Pedestrian gid 14 | Chiều cao lệch: Khánh 1,811 m; Loan 1,550 m | Nhóm chốt theo thông số Loan (E06); Khánh đã cập nhật `p2/1.json`, ghép hiện không báo lệch kích thước |
| P2 | An → Quân | 15 | Pedestrian gid 12 (x≈30,7; y≈−3,4) | Chiều dài lệch: An 0,660 m; Quân 0,812 m | Đã sửa theo chuẩn An; backup 13/12 xác nhận f15 = 0,660 m |
| P2 | An → Quân | 15 | Pedestrian gid 16 (x≈24,4; y≈8,8) | Chiều dài lệch: An 0,720 m; Quân 0,909 m | Đã sửa theo chuẩn An; backup 13/12 xác nhận f15–18 = 0,720 m |
