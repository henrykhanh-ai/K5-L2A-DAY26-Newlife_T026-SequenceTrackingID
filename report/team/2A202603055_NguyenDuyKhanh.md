# Báo cáo cá nhân — NguyenDuyKhanh-2A202603055

## 1. Thông tin thành viên

- Họ tên: Nguyễn Duy Khánh
- MSSV: 2A202603055
- Email: 285175598+henrykhanh-ai@users.noreply.github.com
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–4
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

Trong bài Day 26 này, em đảm nhận vai trò trưởng nhóm Newlife_T026. Em phụ trách phân công công việc, quản lý GitHub, tổng hợp và ghép dữ liệu của các thành viên, đồng thời trực tiếp gán cuboid và tracking từ frame 0 đến frame 4.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** số liệu lấy từ `nop_bai/p1/goc/1.json`.
  - Ở bước hiệu chỉnh, cả bốn thành viên cùng gán độc lập frame 0 và frame 12. Ban đầu ở frame 0 em ghi nhận 12 vật, trong khi Loan và An ghi nhận 13, Quân ghi nhận 15. Ở frame 12 em ghi nhận 11 vật, Loan 10, An và Quân 12. Sự khác biệt chủ yếu nằm ở những người đi bộ bị che khuất và những chiếc xe ở xa. Sau khi đối chiếu, nhóm thống nhất dựa trên ba điều kiện là nhìn thấy trên camera, có ít nhất 10 điểm LiDAR và nằm trong phạm vi 40 mét. Bản gốc cuối cùng của em có 14 cuboid ở frame 0 và 11 cuboid ở frame 12.
- **Phase 1 (cuboid):** 71 cuboid ở frame 0–4, gồm 53 Pedestrian, 10 Car, 5 Cyclist, 3 Van; số cuboid theo frame 0–4 lần lượt là 14, 14, 15, 15, 13.
  - Trường hợp em thấy khó nhất là hai người đứng phía sau chiếc xe bên trái, vì trên camera chỉ nhìn thấy phần đầu và vai, còn dữ liệu LiDAR cũng không đầy đủ. Ban đầu em đặt khối theo phần nhìn thấy nên chiều cao bị thiếu và đáy khối bị lơ lửng.
- **Kiểm chéo & sửa lỗi:** so `nop_bai/p1/goc/1.json` với `nop_bai/p1/1.json`:

  | Frame | Vật | Trước sửa | Sau sửa |
  |---|---|---|---|
  | 0–3 | 2 Pedestrian bên trái (C01) | Cao 0,62–1,37 m; đáy z từ −1,17 đến −0,55 m | Cao 1,69–1,84 m; đáy z từ −1,68 đến −1,66 m |
  | 0 | Car (x≈23,9, y≈6,2) | Dài 5,75 m | Dài 4,00 m |
  | 2–4 | Van | Dài 4,33 m | Dài 4,80 m |

  - Khi kiểm chéo, em rà soát lại trường hợp này, điều chỉnh chiều cao lên khoảng 1,7 đến 1,84 mét và hạ đáy khối xuống mặt đường. Ngoài ra, em cũng sửa một chiếc Car từ chiều dài 5,75 mét xuống 4 mét và điều chỉnh Van từ 4,33 mét lên 4,8 mét.
- **Phase 2 (tracking & `gid`):** 15 Track với 15 `gid` (1–3, 6–17) trong `nop_bai/p2/goc/1.json`. Van (`gid` 15) có ở frame 2–4; hai Pedestrian `gid` 10 và 11 có ở frame 0–3; 12 vật còn lại có ở cả frame 0–4.
  - Đối với những người đứng sát nhau, em kết hợp ảnh camera với cụm điểm LiDAR, quan sát vị trí tương đối giữa từng người và đối chiếu các frame liên tiếp để tránh gộp nhầm hoặc tráo ID. Trong Phase 2, phần của em có tổng cộng 15 Track với 15 `gid` riêng biệt.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Qua bài này, bài học lớn nhất của em là phải hiểu được kích thước thực tế của vật thể ngay cả khi dữ liệu quan sát không đầy đủ. Đồng thời, khi làm việc nhóm, việc thống nhất guideline từ đầu, kiểm chéo và quản lý ID xuyên suốt chuỗi frame rất quan trọng, vì chỉ cần sai ở một frame gối cũng có thể ảnh hưởng đến kết quả tracking của cả nhóm.
