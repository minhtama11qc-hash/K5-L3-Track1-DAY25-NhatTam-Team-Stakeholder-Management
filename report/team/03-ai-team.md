# Bài 3 · Thiết kế AI team

> Dự án: **AI agent điều phối y khoa và đặt lịch khám**. Nộp 1 trang gồm sơ đồ team (kiến trúc, vai trò hiện có và còn thiếu) và bảng thứ tự tuyển.
> *Lưu ý: Ảnh minh họa khung thiết kế tổng thể (giả định 4 vị trí); phần bảng và phân tích bên dưới đã cập nhật đúng quy mô thực tế **2 thành viên hiện tại** của nhóm NhatTam (Tâm và Nhật).*

**Bản nộp (1 ảnh):**

![Bài 3 · Thiết kế cấu trúc AI team](03-ai-team.jpg)

---

## Kiến trúc team và Team Topologies

- **Giai đoạn dự án:** Thử nghiệm, chuẩn bị thí điểm (pilot) tại **1 cơ sở bệnh viện** (khoa Khám bệnh, khám ngoại trú đặt trước).
- **Kiến trúc lựa chọn:**
  - **Hiện tại (0–6 tháng):** **Tập trung (một nhóm chung — 2 người)**.
    - *Nhu cầu phối hợp:* Team chỉ làm 1 sản phẩm tại 1 cơ sở thí điểm nên cần trao đổi trực tiếp hằng ngày giữa phần nghiệp vụ/giao diện (Tâm) và phần AI/eval/tích hợp (Nhật) để sửa nhanh theo phản hồi của lễ tân và trưởng khoa.
    - *Lợi ích của mô hình:* Ra quyết định nhanh, không tốn chi phí điều phối giữa nhiều nhóm nhỏ, đảm bảo đồng bộ bộ test và tiêu chí đạt ngay từ đầu.
    - *Hạn chế cần quản lý:* Chỉ có 2 thành viên kiêm nhiệm nhiều vai trò nên dễ quá tải, kiến thức AI/eval tập trung vào 1 người (rủi ro bus factor) và thiếu chuyên môn y khoa lẫn bảo mật dữ liệu y tế — cần xử lý bằng kế hoạch bổ sung vị trí bên dưới.
  - **Sau 6 tháng (mở rộng nhiều cơ sở):** Chuyển sang **Kết hợp (hub-and-spoke)**. Phần dùng chung (bộ test chuẩn, bảng triệu chứng → chuyên khoa, hạ tầng model, giám sát chất lượng) gom về nhóm trung tâm (*hub*), còn mỗi cơ sở bệnh viện có 1 kỹ sư triển khai tại chỗ (*FDE — spoke*) để thích ứng với quy trình và lịch bác sĩ riêng của từng cơ sở, dùng chung cố vấn y khoa.
- **Loại team theo Team Topologies:** **Stream-aligned team**.
  - *Vì sao phù hợp:* Team chịu trách nhiệm xuyên suốt một luồng giá trị nghiệp vụ độc lập (từ lúc bệnh nhân nhập triệu chứng đến khi lễ tân xác nhận lịch khám đúng chuyên khoa), không phải nhóm làm nền tảng hạ tầng chung (Platform) hay nhóm chỉ tư vấn (Enabling).
  - *Mục tiêu team sở hữu:*
    - **Đầu ra (Output/Outcome):** Bệnh nhân ngoại trú được đặt đúng chuyên khoa ngay lần đầu, nhanh hơn và lễ tân thật sự sử dụng agent hằng ngày. Đo bằng: tỷ lệ gợi ý đúng chuyên khoa **≥ 90%**, thời gian đặt lịch giảm từ **7 → 2 phút**, và tỷ lệ lịch lễ tân xác nhận không cần sửa.
    - **Phạm vi trách nhiệm:** Toàn bộ luồng điều phối y khoa & đặt lịch khám ngoại trú đặt trước (gợi ý chuyên khoa, khung giờ, đánh giá bộ test, kiểm soát ngưỡng an toàn và cơ chế tạm dừng khi dưới 90%); không thay thế quyết định chuyên môn của bác sĩ hay việc xác nhận cuối của lễ tân.

---

## Sơ đồ và vai trò (Hiện tại: 2 người → Sau 6 tháng)

```text
HIỆN TẠI (Tập trung · 2 người, thí điểm 1 cơ sở)          SAU 6 THÁNG (Kết hợp / Hub-and-spoke · nhiều cơ sở)
┌─────────────────────────────────────────────┐           ┌──────────────────────────────────────────────────┐
│ [Đã có] Tâm: Trưởng nhóm kiêm PM, UI/UX     │           │ HUB (Nhóm trung tâm):                            │
│ [Đã có] Nhật: AI, Eval, Output Guard, BE    │   ────►   │  PM, AI/Eval, Backend, Hạ tầng & bảo mật y tế    │
│ ........................................... │           │  + Cố vấn y khoa dùng chung                      │
│ [Thiếu] Cố vấn y khoa                       │           ├──────────────────────────────────────────────────┤
│ [Thiếu] FDE tại bệnh viện                   │           │ SPOKES (Tại từng cơ sở):                         │
│ [Thiếu] Hạ tầng & bảo mật dữ liệu y tế      │           │  Cơ sở A: 1 FDE · Cơ sở B: 1 FDE · Cơ sở C: 1 FDE│
└─────────────────────────────────────────────┘           └──────────────────────────────────────────────────┘
```

| Vai trò | Hiện tại (2 người): có / thiếu | Sau 6 tháng (mở rộng): cần có / còn thiếu | Trách nhiệm chính |
| --- | --- | --- | --- |
| Trưởng nhóm kiêm PM & Frontend (bệnh nhân, bác sĩ, lễ tân) | **Có** (Tâm kiêm nhiệm) | **Cần tách riêng** PM và Frontend dev | Làm việc với Ban GĐ, Trưởng khoa; quản lý tiến độ, phạm vi thí điểm; xây giao diện người dùng |
| AI Engineer, Eval, Output Guard & Backend tích hợp | **Có** (Nhật kiêm nhiệm) | **Cần tách riêng** AI/Eval và Backend/HIS | Xây dựng agent, bộ test, cơ chế output guard, ngưỡng tạm dừng 90%, tích hợp API chỉ đọc HIS |
| Cố vấn y khoa (bác sĩ khám bệnh nhiều năm) | **Thiếu** | **Cần có** (dùng chung toàn hệ thống) | Duyệt danh mục triệu chứng → chuyên khoa, tiêu chí chuyển cấp cứu, chấm bộ test ca thật |
| Kỹ sư triển khai tại bệnh viện (FDE) | **Thiếu** | **Cần có** (1 FDE cho mỗi cơ sở A, B, C) | Ngồi cùng lễ tân ghi nhận ca phải sửa, điều chỉnh nhanh quy trình triển khai và thu thập bằng chứng |
| Kỹ sư hạ tầng, bảo mật dữ liệu y tế | **Thiếu** | **Cần có** (tự tuyển ở nhóm trung tâm) | Thiết kế luồng dữ liệu, phân quyền, nhật ký truy cập, kết nối HIS an toàn để qua thẩm định CNTT/bảo mật |

---

## Thứ tự bổ sung 3 vị trí ưu tiên

| Thứ tự | Vị trí | Cách có (Tự tuyển / thuê ngoài / hợp tác) | Vì sao cần ở thứ tự này |
| ---: | --- | --- | --- |
| **1** | **Cố vấn y khoa** (bác sĩ khám bệnh nhiều năm) | **Hợp tác, bán thời gian** | Nghẽn lớn nhất hiện tại là **độ tin cậy chuyên môn**: bảng triệu chứng → chuyên khoa và bộ test cần bác sĩ có kinh nghiệm xác nhận thì Trưởng khoa và Ban giám đốc mới tin con số 90% để cho thí điểm. |
| **2** | **Kỹ sư triển khai tại bệnh viện (FDE)** | **Tự tuyển** | Khi bước vào giai đoạn thí điểm tại cơ sở, cần người ngồi cạnh lễ tân ghi nhận trực tiếp những ca agent gợi ý sai, sửa nhanh và mang bằng chứng thực tế về cho nhóm 2 người. |
| **3** | **Kỹ sư hạ tầng, bảo mật dữ liệu y tế** | **Thuê ngoài trước, tự tuyển khi mở rộng** | Kết nối HIS (chỉ đọc lịch) và lưu trữ dữ liệu sức khỏe bắt buộc phải qua thẩm định của phòng CNTT & bảo mật; nhóm 2 người hiện chưa có kinh nghiệm chuyên sâu về bảo mật y tế, nên thuê ngoài tư vấn/triển khai giai đoạn thí điểm trước khi tự tuyển ở tháng thứ 6. |
