# Bài 1 · Sơ đồ stakeholder và chiến lược

> Dự án: **AI agent điều phối y khoa và đặt lịch khám**. Bối cảnh giả định: triển khai tại một hệ thống bệnh viện cụ thể. Người dùng: bệnh nhân, bác sĩ, lễ tân.

**Bản nộp (1 ảnh):**

![Bài 1 · Sơ đồ stakeholder và chiến lược](01-stakeholder.png)

Phần chữ bên dưới chép lại nội dung trong ảnh để dễ đọc.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Ban giám đốc bệnh viện (Champion) · Phòng CNTT (chưa duyệt) · Bộ phận bảo mật, pháp chế dữ liệu y tế (có thể chặn). *Không để bất ngờ; báo ngắn gọn ở mỗi mốc.* | **Quản lý chặt:** Trưởng khoa Khám bệnh (Champion) · Lễ tân, điều phối viên (thận trọng) · Bác sĩ khám (thận trọng). *Làm việc hằng tuần; mời cùng quyết định.* |
| **Ảnh hưởng thấp** | **Theo dõi:** Phòng tài chính, thu ngân, BHYT (trung lập) · Sở Y tế, các cơ sở khác trong hệ thống (trung lập). *Thông báo chung; xem lại khi sang giai đoạn mới.* | **Thông tin đầy đủ:** Bệnh nhân (ủng hộ) · Điều dưỡng các phòng khám (trung lập). *Cập nhật thường xuyên; lấy feedback.* |

> Người quyết định agent có được dùng thật hay không là lễ tân và bác sĩ, không phải ban giám đốc: họ dùng hằng ngày và chịu trách nhiệm khi agent xếp sai chuyên khoa.

## Đánh giá và chiến lược

**Top 2 Champion:** Ban giám đốc, Trưởng khoa Khám bệnh. **Top 2 thận trọng / Blocker:** Lễ tân và điều phối viên (thận trọng), Bảo mật và pháp chế (có thể chặn). Bác sĩ khám cũng thận trọng; Phòng CNTT chưa duyệt.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Ban giám đốc | Giữ hài lòng · Champion | Giảm quá tải, tăng hài lòng của bệnh nhân / rủi ro uy tín nếu sai | Sự cố làm ảnh hưởng uy tín bệnh viện | Báo cáo 1 trang mỗi tháng: số lượt đặt, tỷ lệ gợi ý đúng chuyên khoa | Cuối mỗi tháng |
| Trưởng khoa Khám bệnh | Quản lý chặt · Champion | Giảm ùn tắc khu khám / phải đổi quy trình khoa | Bệnh nhân bị chuyển sai khoa, phải khám lại | Mời duyệt danh mục triệu chứng → chuyên khoa và tiêu chí đạt | Tuần này |
| Lễ tân, điều phối viên | Quản lý chặt · thận trọng | Bớt nghe máy, bớt nhập tay / lo bị thay thế, bị trách khi xếp sai | Chịu trách nhiệm khi agent xếp sai lịch | Agent chỉ đề xuất, lễ tân xác nhận; mời chấm bộ test 50 ca thật | Tuần này |
| Bảo mật, pháp chế | Giữ hài lòng · có thể chặn | Ít lợi ích trực tiếp / chịu trách nhiệm nếu lộ dữ liệu | Lộ dữ liệu sức khỏe của bệnh nhân | Gửi sơ đồ luồng dữ liệu, phân quyền, nhật ký truy cập; xin lịch thẩm định | Thứ Hai tới |
