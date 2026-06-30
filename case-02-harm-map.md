# Harm Map Worksheet — Case 2: Epic Sepsis Prediction Model

**Ngành:** Y tế / Health Assistant  
**Case:** Epic Sepsis Prediction Model – Hiệu suất thực tế thấp (JAMA Intern Med, 2021)

---

## Harm Map

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Mô hình bỏ sót ca sepsis thật (false negative — 82% ca không được cảnh báo) | Bệnh nhân sepsis nội trú | **Bias / Fairness** (model performance kém trên ca thực tế) | **Model** (performance thực tế thấp hơn nhiều so với benchmark nội bộ Epic) | Can thiệp y tế bị trì hoãn → tình trạng nhiễm trùng huyết xấu đi → tổn thương nội tạng → tử vong tiềm năng | **Injury** | **Critical** | **High** | **High** | **High** | Sensitivity chỉ 18.3% nghĩa là 81.7% ca sepsis không được mô hình cảnh báo; sepsis cần can thiệp trong "golden hour"; mô hình Epic được triển khai tại hàng trăm bệnh viện → scale lớn |
| Alert fatigue: quá nhiều false positive khiến nhân viên y tế bỏ qua cảnh báo (kể cả cảnh báo đúng) | Y tá, điều dưỡng, bác sĩ ICU | **Escalation failure** | **UX** (threshold cảnh báo không được calibrate tốt; không có cơ chế giảm nhiễu) | Bệnh nhân thật cần can thiệp bị bỏ qua vì nhân viên đã "quen bỏ qua" alert; burnout nhân viên y tế | **Injury** | **Critical** | **High** | **High** | **High** | 12 false alerts / 1 true positive = nhiễu quá lớn; pattern alert fatigue đã được ghi nhận rộng rãi trong y tế (IT/device alerts nói chung); đây là worst case khi AI false positive rate cao |
| Bệnh viện không thể tự đánh giá mô hình vì Epic không công bố code/methodology | Bệnh viện, hệ thống y tế | **Over-reliance** | **Safety** (không có transparency/audit requirement; không có external validation bắt buộc) | Bệnh viện mua và triển khai mà không biết performance thật → risk ẩn trong toàn hệ thống | **Opportunity loss** | **High** | **High** | **High** | **High** | Epic là phần mềm EHR lớn nhất Hoa Kỳ; mô hình được triển khai tại hàng trăm bệnh viện mà không ai xác minh độc lập trước khi nghiên cứu Wong et al. công bố |
| Bệnh nhân từ nhóm thiểu số hoặc bệnh nền phức tạp có performance thấp hơn trung bình | Nhóm bệnh nhân thiểu số, người già, người có nhiều bệnh nền | **Bias / Fairness** | **Model** (training data có thể không đại diện cho các nhóm này) | Cùng mức độ nghiêm trọng nhưng nhóm thiểu số ít được cảnh báo hơn → bất bình đẳng y tế | **Injury + Dignity loss** | **Critical** | **Medium** | **Medium** | **High** | Pattern bias trong AI y tế được ghi nhận nhiều (da đen, phụ nữ thường bị underrepresent trong training data lâm sàng) |

---

## Tổng hợp Harm Map

| Yếu tố | Mức | Lý do |
|--------|-----|-------|
| **Severity tổng thể** | Critical | Sepsis có tỷ lệ tử vong cao; bỏ sót = hậu quả không đảo ngược |
| **Scale** | High | Hàng trăm bệnh viện triển khai Epic, hàng chục nghìn bệnh nhân/ngày |
| **Probability** | High | Đã được xác nhận bằng nghiên cứu trên 38,455 bệnh nhân thực tế |
| **Frequency** | High | Lỗi xảy ra hệ thống — không phải edge case mà là pattern thường ngày |

## Failure mode chủ đạo

**Model performance gap** là gốc rễ: khoảng cách giữa benchmark nội bộ của Epic và hiệu suất thực tế khi triển khai trên bệnh nhân đa dạng, với điều kiện lâm sàng phức tạp hơn. Đây là failure ở layer **Model**.

**Alert fatigue** là hậu quả kép: khi false positive quá cao, hệ thống tạo ra một vòng xoáy nguy hiểm — nhân viên y tế mất tin vào AI → bỏ qua alert → bệnh nhân thật bị bỏ sót. Failure ở layer **UX**.

**Thiếu transparency** từ Epic (không công bố code, không có external validation bắt buộc) cho phép lỗi này tồn tại trong hàng trăm bệnh viện trước khi bị phát hiện bởi nghiên cứu độc lập. Failure ở layer **Safety**.
