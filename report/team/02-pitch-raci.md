# Bài 2 · Pitch kết luận trước và RACI

> Dự án: **AI agent điều phối y khoa và đặt lịch khám**. Stakeholder chính: **Ban giám đốc bệnh viện**.

**Bản nộp (1 ảnh):**

![Bài 2 · Pitch kết luận trước và RACI](02-pitch-raci.png)

Phần chữ bên dưới chép lại nội dung trong ảnh để dễ đọc.

## Stakeholder chính

- Người / vai trò: Ban giám đốc bệnh viện
- Mối lo chính: An toàn người bệnh và uy tín bệnh viện. Nếu AI gợi ý sai chuyên khoa, bệnh nhân khám sai, phải khám lại và khiếu nại. Ngoài ra còn chi phí và câu hỏi khi sai thì ai chịu trách nhiệm.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Thí điểm agent tại khoa Khám bệnh của một cơ sở trong 2 tháng, chỉ cho khám ngoại trú đặt trước. Agent chỉ gợi ý chuyên khoa và khung giờ; lễ tân xác nhận lịch, bác sĩ duyệt ghi chú trước khi lưu.
- **Lý do:** (1) Giảm tải tổng đài và quầy lễ tân giờ cao điểm. (2) Bệnh nhân đến đúng chuyên khoa ngay lần đầu, ít phải chuyển khoa. (3) Rủi ro kiểm soát được vì người xác nhận cuối vẫn là nhân viên bệnh viện.
- **Bằng chứng:** Trên bộ test do lễ tân và trưởng khoa chấm, agent gợi ý đúng chuyên khoa 90%; thời gian đặt một lịch giảm từ khoảng 7 phút xuống khoảng 2 phút; 10% ca còn lại được lễ tân phát hiện và sửa trước khi xác nhận.
- **Việc cần quyết định:** Giao trưởng khoa Khám bệnh phụ trách nghiệp vụ thí điểm và cho phép kết nối chỉ đọc lịch bác sĩ từ hệ thống bệnh viện (HIS), trước ngày 25/12/2026.

**Phản biện có khả năng gặp:** "Nếu AI gợi ý sai, bệnh nhân khám nhầm khoa thì ai chịu trách nhiệm?"

**Câu trả lời:** Agent không chẩn đoán, chỉ gợi ý chuyên khoa; triệu chứng nguy hiểm được chuyển ngay sang cấp cứu. Lễ tân xác nhận mọi lịch nên trách nhiệm cuối vẫn thuộc về người. Nếu tỷ lệ gợi ý đúng tụt dưới mức 90% đã đo, team tạm dừng agent ngay. Cách tiếp cận: thu hẹp phạm vi và giải thích.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: hỏi trước khi làm · I: báo sau khi làm. Mỗi dòng đúng một A, ít nhất một R; AI không là A. FDE: kỹ sư triển khai tại bệnh viện. Bốn dòng đầu là việc của team. Dòng có dấu \* là quyết định thuộc thẩm quyền của bệnh viện: team chuẩn bị đề xuất và ghi lại để biết cần xin quyết định của ai.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Lấy yêu cầu: bảng triệu chứng → chuyên khoa, tiêu chí đạt | FDE | PM | AI Eng, Lễ tân, Trưởng khoa | Ban GĐ |
| Xây bộ test trên ca thật của bệnh viện | AI Eng, FDE | PM | Lễ tân, Trưởng khoa | |
| Hồ sơ luồng dữ liệu, phân quyền, nhật ký truy cập | AI Eng | PM | CNTT, bảo mật | |
| **Tạm dừng agent khi gợi ý đúng dưới 90%** | AI Eng | PM | FDE | Lễ tân, Trưởng khoa, Ban GĐ |
| Cho phép kết nối HIS (chỉ đọc lịch) \* | PM | CNTT, bảo mật | AI Eng | Ban GĐ |
| **Quyết định dùng chính thức** \* | PM | Ban GĐ | FDE, Lễ tân, Trưởng khoa, CNTT/bảo mật | |

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
