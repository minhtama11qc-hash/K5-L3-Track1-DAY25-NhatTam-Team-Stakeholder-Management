# Bài 4 · Team Health & Growth Plan

> Dự án: **AI agent điều phối y khoa và đặt lịch khám**. Kế hoạch 1 trang cho 30 ngày tới.
> *Lưu ý: Ảnh bên dưới là bản trình bày khung kế hoạch; bảng điểm và phân công trong file này đã được cập nhật theo **điểm chấm thực tế của 2 thành viên nhóm NhatTam (Tâm và Nhật)** từ [phiếu nháp cá nhân](../working/04-diem-ca-nhan.md).*

**Bản nộp (1 ảnh):**

![Bài 4 · Team Health & Growth Plan](04-team-health-growth.jpg)

---

## Hiện trạng (tổng hợp từ 2 thành viên: Tâm & Nhật)

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng quan sát |
| --- | :---: | :---: | --- |
| **Chất lượng AI** | **4,0** | **3 – 5** | Đạt 90% nhưng bộ test còn nhỏ, chưa có bác sĩ chấm, chưa tách tỷ lệ đúng theo từng chuyên khoa |
| **Tiến độ** | **2,5** | **2 – 3** | Chưa chốt được bệnh viện/khoa Khám bệnh cụ thể để chạy thí điểm |
| **Tinh thần team** | **3,5** | **3 – 4** | Ổn định, phối hợp tốt, nhưng phần việc AI/eval đang dồn vào 1 người (Nhật) |
| **Tốc độ ra sản phẩm** | **3,5** | **3 – 4** | Bản demo đã chạy được luồng chính, nhưng chưa test thực tế với lễ tân và bệnh nhân thật |

- **Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** **Chất lượng AI (3 – 5, lệch 2 điểm)**. Tâm chấm 5 vì thấy con số 90% là cao so với mục tiêu ban đầu; Nhật (phụ trách AI & eval) chấm 3 vì 90% mới đo trên bộ test nhỏ, chưa có bác sĩ kiểm duyệt và chưa biết sai rơi vào chuyên khoa nào. **Điều rút ra:** Nhóm chưa thống nhất bằng văn bản thế nào là "gợi ý đúng", ca nào bắt buộc chuyển cấp cứu và chuẩn nào là "đủ tốt" để mang đi thí điểm.

---

## Kế hoạch 30 ngày

| 3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| **1. Chưa thống nhất định nghĩa "đúng" và chưa có bác sĩ kiểm chứng bộ test** | **Tuần 1:** Viết tài liệu 1 trang định nghĩa "gợi ý đúng", danh sách triệu chứng bắt buộc chuyển cấp cứu và ngưỡng tạm dừng (< 90%).<br>**Tuần 1–2:** Tìm và mời 1 cố vấn y khoa chấm mở rộng bộ test lên ≥ 50 ca thật và báo cáo tỷ lệ đúng theo từng chuyên khoa. | Cả 2 (Tuần 1); Tâm liên hệ cố vấn, Nhật chạy eval theo chuyên khoa | Có văn bản 1 trang được 2 người ký thống nhất; có báo cáo độ chính xác theo từng chuyên khoa kèm xác nhận của cố vấn y khoa |
| **2. Kiến thức AI và eval dồn vào một người (rủi ro bus factor)** | **Tuần 2–3:** Nhật hướng dẫn Tâm chạy bộ eval cùng mỗi tuần, đọc confusion matrix và phân tích lỗi theo chuyên khoa. | Nhật (hướng dẫn), Tâm (thực hành) | Đến cuối tuần 3, Tâm tự chạy được script eval và đọc/giải thích được báo cáo lỗi mà không cần Nhật hỗ trợ |
| **3. Chưa có bằng chứng đo từ người dùng thật (thời gian 7 → 2 phút mới là ước tính)** | **Tuần 3–4:** Xin quan sát trực tiếp lễ tân tại 1 phòng khám/bệnh viện trong 1 buổi để đo thời gian đặt lịch thực tế và ghi nhận các ca lễ tân phải sửa. | Tâm (liên hệ, quan sát quy trình), Nhật (ghi log lỗi agent) | Có bảng đo thời gian thực tế trước/sau và danh sách lỗi thật từ ít nhất 1 buổi quan sát làm bằng chứng cho pitch thí điểm |

---

## Năng lực cần nâng và vị trí cần hỗ trợ

- **Một năng lực cần nâng cho một vai trò:** **Trưởng nhóm kiêm PM/Frontend (Tâm)** — trục **Technical**, nâng từ **L1 (AI Literate)** lên **L2 (AI Practitioner)**. Hoạt động phát triển: trong 30 ngày tới, học cách đọc tỷ lệ đúng theo từng chuyên khoa, đọc confusion matrix và tự chạy bộ eval hằng tuần cùng Nhật để cả 2 thành viên đều đánh giá được chất lượng AI.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Cố vấn y khoa (bác sĩ khám bệnh nhiều năm), hình thức hợp tác bán thời gian**. Lý do: nhóm 2 người đều không có nền tảng chuyên môn y khoa; cần bác sĩ duyệt bảng triệu chứng → chuyên khoa, tiêu chí chuyển cấp cứu và chấm bộ test thì mới gỡ được nút thắt tin cậy khi trình Trưởng khoa và Ban giám đốc.
