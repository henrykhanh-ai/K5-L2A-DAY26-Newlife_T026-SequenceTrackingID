# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| D02 | Mọi frame, vật gần ngưỡng 40 m | Đo 40 m đến đâu và từ đâu? | Đo đến tâm Cuboid, tính từ vị trí xe ghi hình ở từng frame, không từ gốc tọa độ cố định. Gán khi thấy trên camera, đủ ít nhất 10 điểm LiDAR và trong phạm vi 40 m tính từ xe. | Loan |
| D03 | Mọi frame, vật ít điểm LiDAR | Ngưỡng điểm, cách dùng uncertain, ai hỗ trợ đếm? | Dưới 10 điểm LiDAR không gán ở Phase 1. uncertain chỉ dùng khi không chắc lớp hoặc kích thước. Vật sát ngưỡng phải đếm lại, nhờ người thứ hai đếm độc lập; không xác nhận được ít nhất 10 điểm thì không gán. Trước khi khóa bản gốc, người thứ hai chỉ hỗ trợ đếm điểm, không xem khối của nhau. | Loan |
| D04 | Mọi frame, phương tiện ngoài 5 lớp | Xử lý thế nào? | Không thêm lớp, không gán. | Loan |
| D05 | Mọi frame, Pedestrian đứng sát nhau | Tách từng người theo căn cứ nào, không tách được thì sao? | Tách người theo cụm điểm và camera. Đã đối chiếu camera và LiDAR mà vẫn không tách được từng người thì không tạo khối dựa trên suy đoán. | Loan |
| D06 | Mọi frame, vật bị che | Đánh giá occlusion theo nguồn nào? | Ưu tiên ảnh camera, LiDAR hỗ trợ. | Loan |
| D07 | Mọi frame, vật chỉ thấy một phần | Lấy kích thước theo frame nào? | Lấy kích thước từ frame thấy rõ nhất. | Loan |
| D08 | Frame 0 và 12, khối hiệu chỉnh | Có giữ khối hiệu chỉnh trong file bàn giao? | Giữ nguyên backup gốc, để tools/ghep.py lọc theo khúc; không sửa goc/. | Loan |
| D09 | Mọi frame, Pedestrian đứng yên | Đặt hướng theo căn cứ nào? | Theo phía mặt người (nhìn mặt, vai, ngực); không rõ thì theo hướng di chuyển ở frame gần nhất; vẫn không rõ thì tạm đặt cùng chiều xe ghi hình và ghi chú ca áp dụng (quy ước tạm, không phải hướng đã xác minh). | Loan |
| D10 | Mọi frame, vật bị che nhiều | Khi nào occlusion = 2, khi nào không gán? | Occlusion không thay điều kiện gán: phải thấy trong camera, đủ ít nhất 10 điểm LiDAR, trong 40 m. occlusion = 2 chỉ khi bị che quá nửa. | Loan |
| D11 | Mọi frame, vật bị cắt mép ảnh | Có gán không? | Vẫn gán nếu đủ điều kiện gán: vẽ khối theo kích thước thật của vật và đặt truncated = có. | Loan |
| C01 | Frame 0, hai Pedestrian tại x≈21, y≈8 | Có gán không? | Gán hai Pedestrian, từng người khi thấy trong camera, trong phạm vi 40 m và đủ ít nhất 10 điểm LiDAR; occlusion đánh giá riêng từng frame. | Loan |
| C02 | Frame 0 và 12, Pedestrian đứng riêng (x≈20–23, y≈−9) | Có gán không? | Gán khi thấy trong camera, trong phạm vi 40 m và đủ ít nhất 10 điểm LiDAR; occlusion đánh giá riêng từng frame. | Loan |
| C04 | Frame 0 và 12, Car cách khoảng 32 m | Có gán không, occlusion thế nào? | Gán ở frame đủ 10 điểm LiDAR; occlusion đánh giá riêng từng frame. | Loan |
| C05 | Frame 0 và 12, Car cách khoảng 25 m | Mũi khối chỉ hướng nào? | Đầu xe quay về phía xe ghi hình, đặt mũi khối về phía xe ghi hình. | Loan |
