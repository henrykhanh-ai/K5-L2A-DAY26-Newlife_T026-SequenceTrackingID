# Báo cáo cá nhân — LeNgocBichLoan-2A202603070

## 1. Thông tin thành viên

- Họ tên: Lê Ngọc Bích Loan
- MSSV: 2A202603070
- Email: 190010584+panii273@users.noreply.github.com
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline và tổng hợp sổ quyết định

## 2. Phần việc phụ trách

- Gán nhãn độc lập frame 0 và frame 12 để hiệu chỉnh guideline.
- Gán cuboid dạng Shape ở frame 4–9 (Phase 1).
- Tổng hợp các quyết định chung vào `QUYET_DINH.md`.
- Kiểm chéo annotation của Nguyễn Thị Thúy An ở frame 9–15.
- Tracking và gán `gid` ở Phase 2; phối hợp với Khánh và An tại các frame gối.
- Xử lý lỗi từ kiểm chéo, giữ các bản gốc và bàn giao dữ liệu cho trưởng nhóm.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** frame 0 có 13 cuboid, frame 12 có 10 cuboid. `QUYET_DINH.md` có 21 mục: D01–D11 (quy tắc gán), C01–C05 (ca hiệu chỉnh), E01–E05 (frame gối, do An và Quân chốt). Phần của em là tổng hợp và ghi nhận các quyết định nhóm đã thống nhất.

- **Phase 1 (cuboid):** bản gốc có 107 Shape, gồm 84 Shape ở frame 4–9 (54 Pedestrian, 18 Car, 6 Cyclist, 6 Van) và 23 Shape ở hai frame hiệu chỉnh. Đã chỉnh yaw Car B theo C05, xuất backup và bàn giao bản gốc cho trưởng nhóm.

- **Kiểm chéo & sửa lỗi:**
  - Kiểm An, frame 9–15, bản SHA256 `6c160949…`, ba lượt: đối chiếu frame gối 9; rà camera và LiDAR frame 9–15; kiểm frame 15 và E01–E05. Không có yêu cầu sửa bổ sung tại thời điểm kiểm.
  - Pedestrian `gid` 6, f5 (lơ lửng): hạ đáy cuboid 0,18 m; chiều cao thay đổi từ 1,53 m thành 1,77 m. Góc Side thiếu điểm mặt đường ngay dưới chân; đối chiếu Front không thấy khoảng hở rõ nên giữ vị trí đã chỉnh.
  - Car `gid` 2, f6 (dài 4,20 m): chỉnh về 3,49 × 1,65 × 1,49 m.
  - Van `gid` 15: áp dụng 4,61 × 2,10 × 2,00 m theo E01.
  - Pedestrian `gid` 9: nối khối f4 còn rời, Track đủ f4–9.

- **Phase 2 (tracking & `gid`):**
  - 14 Track ở lần rà gần nhất: 9 Pedestrian, 3 Car, 1 Cyclist, 1 Van. Không trùng `gid`, không còn Shape rời ở frame 4–9.
  - Frame 9 có 13 vật. `gid` 16 đủ f4–9; `gid` 17 kết thúc ở f8, Outside từ f9; cấp mới `gid` 18 cho Car xa và thống nhất với Khánh.
  - Với An: 13/13 `gid` khớp ở frame 9, lệch tâm khi ghép thử 0,00 m (theo An báo); `gid` 9 và 18 bên An để Shape ở frame gối.

- **Hạn chế còn tồn tại:**
  - `gid` 10: có căn cứ nhận diện ở f4, chưa quyết định bổ sung.
  - `gid` 11: chưa xác nhận đủ điều kiện LiDAR ở f5–9.
  - `gid` 19: chưa tách chắc điểm của xe khỏi cụm lân cận.
  - `gid` 18: giữ nguyên Track; chênh lệch số điểm LiDAR giữa các thành viên chưa giải quyết.
  - Kích thước: Car, Van và Cyclist nhất quán trong mỗi Track; Pedestrian có chiều cao nhất quán, chiều dài và chiều rộng chênh lệch không quá 0,2 m, nằm trong dung sai guideline.
  - Bàn giao Phase 2 trễ so với hạn 23:50.

- **Sử dụng AI:**
  - Claude: chuẩn bị task, hướng dẫn thao tác CVAT; backup, xuất dữ liệu, tính SHA256; ghép Phase 1; thống kê Track, `gid`, kích thước; lập bảng bàn giao; soạn câu chữ trong sổ quyết định (gồm D01) và biên bản kiểm chéo; dựng trang hỗ trợ kiểm chéo; commit, push.
  - ChatGPT: theo dõi tiến độ, Google Sheet, tin nhắn nhóm, hướng dẫn công việc, kiểm cấu trúc file backup, tổng hợp dữ kiện và dàn ý báo cáo.
  - Mục 1–4 của báo cáo này được AI tổng hợp từ dữ kiện công việc.
  - Claude từng sàng lọc tự động dữ liệu của An bằng point cloud; việc này có thể vượt phạm vi cho phép trong `RULES.md`. Kết quả đó không được dùng thay cho kiểm tra trực tiếp.

## 4. Bằng chứng

- Bản gốc cá nhân:
  - `nop_bai/p1/goc/2.json` (commit `0ade7c6` của Khánh), SHA256 `e5a91c350de5511504ecdd40831514a1a0afa22a729ed680b7d5e4ca86d658d0`
  - `nop_bai/p2/goc/2.json` (commit `0988d8d`, push ngày 13/12, sau hạn), SHA256 `2b6fe9a8a23db7f2b929369c1789c34dff9f917c7c3fea2da8a4ef9592e845ed`
- Bản sau sửa: `nop_bai/p1/2.json` (giống hệt bản gốc, không sửa sau khoá); `nop_bai/p2/2.json` (commit `39778ac`), SHA256 `3ab7c6763dfa6dacc37da7c6158c0c0f278a8235ff85656db761a4943afd89f8`
- Ghi nhận khác: `QUYET_DINH.md` (`65cbd21` đến `ad160c2`); `KIEM_CHEO.md` (`b1665d9`, `2f6def5`, `706000b`, `a635148`); `SO_ID.csv`; đã nộp URL repository trên LMS.

## 5. Tự đánh giá và bài học rút ra

**Kiến thức học được:** Em hiểu được Shape chỉ là hộp ở từng frame, còn Track giúp theo dõi cùng một vật qua nhiều frame. Em cũng biết cách dùng gid, đặt keyframe và bật Outside khi vật không còn trong cảnh.

**Kỹ năng thực hành:** Em đã biết gán Cuboid 3D và đối chiếu hình Camera với điểm LiDAR để kiểm tra vị trí, kích thước hộp. Em cũng tập theo dõi một vật thể qua nhiều frame.

**Khó khăn:** Em khó phân biệt các Pedestrian đứng gần nhau và khó xác định điểm LiDAR nào thuộc đúng người. Việc thống nhất gid cũng cần kiểm tra kỹ để tránh nhầm người này với người khác.

**Sai sót cá nhân:** Em từng để Cuboid bị lơ lửng và kích thước chưa nhất quán. Có Shape em tưởng đã hoàn thành nhưng thật ra chưa được nối thành Track.

**Phối hợp nhóm:** Nhóm em đã thống nhất 21 quyết định và em kiểm chéo bài của An. Khi đối chiếu frame gối 9 thì gid khớp 13/13, theo kết quả ghép thử của An.

**Quản lý thời gian:** Phase 2 của em bị trễ, chủ yếu vì em mất nhiều thời gian ở build phase và công việc cá nhân. Lần sau em sẽ chia mốc thời gian và báo nhóm sớm khi bị kẹt.

**Hướng cải thiện:** Em sẽ kiểm tra lại sau khi Save và chuẩn hóa kích thước ngay sau khi nối Track. Em cũng sẽ chủ động bàn giao gid và backup sớm hơn.
