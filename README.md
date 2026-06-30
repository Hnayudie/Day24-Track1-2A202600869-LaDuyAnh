# Day 24 – Case Study Hunt và Harm Map theo Ngành

**Học viên:** Lã Duy Anh — Mã HV: 2A202600869  
**Ngành chọn:** Y tế / Symptom Checker / Health Assistant

## Cấu trúc repo

| File | Mô tả |
|------|-------|
| `industry-risk-snapshot.md` | Bảng chấm risk profile ngành Y tế |
| `case-01-brief.md` | Brief Case 1 — IBM Watson for Oncology |
| `case-01-harm-map.md` | Harm Map Worksheet — Case 1 |
| `case-02-brief.md` | Brief Case 2 — Epic Sepsis Prediction Model |
| `case-02-harm-map.md` | Harm Map Worksheet — Case 2 |
| `case-03-brief.md` | Brief Case 3 — Babylon Health AI Triage |
| `case-03-harm-map.md` | Harm Map Worksheet — Case 3 |
| `group-comparison.md` | Bảng so sánh risk profile giữa các ngành (cả bàn — điền sau) |

## Tổng hợp ngắn — Pattern rủi ro ngành Y tế

Qua ba case IBM Watson, Epic Sepsis Model và Babylon Health, ngành Y tế nổi bật ba pattern rủi ro cốt lõi:

1. **Grounding failure**: Mô hình được huấn luyện trên dữ liệu không đại diện (case giả định, benchmark chọn lọc) nhưng được triển khai trên bệnh nhân thực — tạo ra khoảng cách lớn giữa hiệu suất công bố và hiệu suất thực tế.

2. **Alert fatigue và over-reliance**: Khi AI tạo ra quá nhiều false positive, nhân viên y tế mất tin tưởng và bỏ qua cảnh báo; khi AI được quảng cáo quá mức, bệnh viện triển khai mà không có human-in-the-loop đủ mạnh.

3. **Irreversibility**: Bỏ sót sepsis, tư vấn điều trị ung thư sai, hoặc triage cấp cứu nhầm đều có thể gây hậu quả không thể đảo ngược — điều mà các ngành rủi ro thấp hơn không phải đối mặt.

Nếu là team sản phẩm, ưu tiên sửa theo thứ tự: **(1)** thiết lập external validation bắt buộc trước khi triển khai, **(2)** giới hạn rõ AI chỉ là "gợi ý hỗ trợ" — bác sĩ ra quyết định, **(3)** theo dõi real-world performance liên tục sau khi ship.
