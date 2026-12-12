# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| D02 | Mọi frame, vật gần ngưỡng 40 m | Đo 40 m đến đâu và từ đâu? | Đo đến tâm Cuboid, tính từ vị trí xe ghi hình ở từng frame, không từ gốc tọa độ cố định. Gán khi thấy trên camera, đủ ít nhất 10 điểm LiDAR và trong phạm vi 40 m tính từ xe. | Loan |
| D03 | Mọi frame, vật ít điểm LiDAR | Ngưỡng điểm, cách dùng uncertain, ai hỗ trợ đếm? | Dưới 10 điểm LiDAR không gán ở Phase 1. uncertain chỉ dùng khi không chắc lớp hoặc kích thước. Trước khi khóa bản gốc, người thứ hai chỉ hỗ trợ đếm điểm, không xem khối của nhau. | Loan |
| D04 | Mọi frame, phương tiện ngoài 5 lớp | Xử lý thế nào? | Không thêm lớp, không gán. | Loan |
| D05 | Mọi frame, Pedestrian đứng sát nhau | Tách từng người theo căn cứ nào? | Tách người theo cụm điểm và camera. | Loan |
| D07 | Mọi frame, vật chỉ thấy một phần | Lấy kích thước theo frame nào? | Lấy kích thước từ frame thấy rõ nhất. | Loan |
| D08 | Frame 0 và 12, khối hiệu chỉnh | Có giữ khối hiệu chỉnh trong file bàn giao? | Giữ nguyên backup gốc, để tools/ghep.py lọc theo khúc; không sửa goc/. | Loan |
