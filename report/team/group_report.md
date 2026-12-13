# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Newlife_T026 (Lớp L2A)
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- Cả 4 thành viên tự gán độc lập **frame 0** và **frame 12** trước khi xem bài nhau. Kết quả số khối ban đầu lần lượt (Khánh, Loan, An, Quân):
  - Frame 0: `12, 13, 13, 15`
  - Frame 12: `11, 10, 12, 12`
  - Các sai lệch tập trung ở nhóm `Car` và `Pedestrian` (gần biên 40 m, ít điểm LiDAR hoặc bị cắt mép ảnh).
- Nhóm họp đối chiếu, thống nhất 11 quy ước chung (`D01`–`D11`) và chốt 5 ca cụ thể (`C01`–`C05`) trong `QUYET_DINH.md`, nổi bật:
  - Đo ngưỡng 40 m từ vị trí xe ghi hình ở từng frame đến tâm cuboid (`D02`).
  - Chỉ gán khi thấy trên camera, trong phạm vi 40 m và đạt tối thiểu 10 điểm LiDAR (`D02`, `D03`).
  - Vật bị cắt mép vẫn vẽ theo kích thước thật và bật `truncated = có` (`D11`); lấy kích thước chuẩn từ frame thấy rõ nhất (`D07`).
  - Hướng `Pedestrian` ưu tiên theo mặt/vai, không rõ thì theo hướng di chuyển gần nhất (`D09`).
- Sau hiệu chỉnh, mỗi người gán khúc riêng (có frame gối `4`, `9`, `15`) và kiểm chéo vòng tròn (Khánh → Loan → An → Quân → Khánh), ghi nhận lỗi và trạng thái sửa tại `KIEM_CHEO.md`.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 22 | 21 (khác biệt máy còn trong nguồn ở frame gối; bản ghép lấy khúc theo người phụ trách) | Lệch kích thước quá 15% (16/21 dòng hiện tại) |
| Phase 2 (`khac_biet_p2.csv`) | 7 | 2 (đã chốt giữ gid 10 và 18 theo bản Khánh ở f4) | Chênh hiện diện ở frame gối; không còn lệch gid hoặc kích thước tại f4 và f9 |

## 4. Ba ca khó nhất

1. **Frame 11–12, người đi bộ ở mép phải ảnh tại `(16,1; −5,2)` (`C03`):** Ban đầu có ý kiến phân vân giữa `Pedestrian` và `Cyclist` do đối tượng nằm sát mép phải khung hình. Sau khi đối chiếu kỹ ảnh camera, nhóm xác nhận đây là người đi bộ mặc áo trắng bị cắt mép ảnh, thống nhất gán `Pedestrian` theo kích thước thật, `truncated = có`, `occlusion = 0`.
2. **Frame 0–3, hai `Pedestrian` đứng gần nhau tại `x≈21, y≈8` (`C01`, `D05`) và vấn đề cao độ đáy khối:** Khi người đứng gần nhau, khó tách ranh giới cụm điểm LiDAR nếu chỉ nhìn một góc; đồng thời nếu chỉ chỉnh ở khung nhìn Top rất dễ để đáy cuboid lơ lửng so với mặt đường. Nhóm chốt tách từng người theo cả ảnh camera và cụm điểm khi đủ ≥ 10 điểm LiDAR, đồng thời kiểm tra khung Side/Front để đáy chạm đường.
3. **Xe đậu xa bị che quá nửa và vật gần biên 40 m (`D02`, `D03`, `D07`, `D10`):** Các xe bị che khuất một phần lớn (`occlusion = 2`, như Car đậu xa `x≈31,2, y≈7,0` ở frame 15–21) hoặc phương tiện sát ngưỡng 40 m (như Van ở đầu chuỗi) có phần đuôi thiếu điểm LiDAR để căn kích thước. Nhóm chốt lấy kích thước chuẩn từ frame thấy rõ nhất, bật `uncertain = có` ở các frame không đủ điểm đối chiếu kích thước và không gán ở frame dưới 10 điểm.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- **Chốt sớm bảng kích thước chuẩn của các vật chung:** Trước khi tách ra gán từng khúc, nên ghi rõ kích thước chuẩn (`dài × rộng × cao`) của từng xe/vật xuất hiện qua nhiều khúc vào `QUYET_DINH.md` để giảm sai lệch ở các frame gối.
- **Checklist kiểm nhanh trước khi Backup Task:** Kiểm tra bắt buộc 3 điểm cho mọi khối: (1) đáy chạm đường trên khung Side/Front, (2) cờ `truncated` khi chạm mép ảnh và `Q` (`Occluded`) theo đúng Phase, (3) tính đồng nhất kích thước của cùng một vật giữa các frame.
- **Cảnh giác khi tạo lại hoặc nhân bản khối:** Khi sửa hoặc sao chép khối sang frame kế tiếp, luôn rà soát lại thuộc tính (`truncated`, `occlusion`, `uncertain`) vì trạng thái ở frame mới có thể thay đổi so với frame gốc.
