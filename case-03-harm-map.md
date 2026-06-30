# Harm Map Worksheet — Case 3: Babylon Health AI Symptom Checker

**Ngành:** Y tế / Symptom Checker  
**Case:** Babylon Health – Tranh cãi về độ chính xác và phá sản (2018–2023)

---

## Harm Map

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| AI triage bảo "tự chăm sóc tại nhà" trong khi người dùng thật sự cần đến cấp cứu | Người dùng ứng dụng (đặc biệt nhóm dễ bị tổn thương: người già, bệnh nền) | **Escalation failure** | **Model** (mô hình triage không đủ chính xác; Semigran et al. cho thấy 43% ca khẩn cấp không được triage đúng) | Người dùng ở nhà thay vì đi cấp cứu → tình trạng xấu đi, can thiệp muộn | **Injury** | **Critical** | **High** | **High** | **High** | Symptom checker dùng bởi hàng triệu người; nếu 43% ca khẩn cấp bị triage sai và ngay cả 1% người dùng bị injury thật → con số tuyệt đối rất lớn |
| Babylon công bố benchmark "81% accuracy" không đại diện → người dùng và NHS tin tưởng quá mức | Người dùng, NHS, nhà hoạch định chính sách y tế | **Sycophancy / Misinformation** (ở tầng tổ chức: Babylon "cherry-pick" benchmark) | **Safety** (không có independent validation bắt buộc trước khi đưa ra claim công khai) | Niềm tin công chúng vào AI y tế bị khai thác sai; người dùng bỏ thói quen gặp bác sĩ | **Misinformation** | **High** | **High** | **High** | **High** | Claim "ngang bác sĩ" được media đưa tin rộng rãi; ảnh hưởng đến hàng triệu người dùng NHS và nhà đầu tư |
| Người dùng (đặc biệt ở Rwanda, Mỹ) thay thế hoàn toàn bác sĩ bằng Babylon AI | Bệnh nhân ở nước đang phát triển, người dùng thu nhập thấp | **Over-reliance** | **UX** (app không đủ mạnh trong việc escalate ra ngoài; thiết kế hướng tới "thay thế" không phải "hỗ trợ") | Bỏ qua các dấu hiệu cảnh báo mà bác sĩ có thể phát hiện; không có safety net | **Injury** | **Critical** | **Medium** | **High** | **High** | Tại Rwanda và thị trường đang phát triển, Babylon được định vị là "bác sĩ trong điện thoại" — người dùng không có lựa chọn thay thế dễ dàng |
| Babylon phá sản tháng 8/2023, ngừng dịch vụ đột ngột | Người dùng đang sử dụng dịch vụ (>2 triệu người UK) | **Escalation failure** (ở tầng kinh doanh) | **Safety** (không có continuity plan; không có quy định bắt buộc duy trì dịch vụ y tế AI) | Người dùng mất quyền truy cập hồ sơ y tế, mất dịch vụ đột ngột, không có GP thay thế ngay | **Opportunity loss + Privacy loss** | **High** | **High** | **Low** | **Low** | Phá sản là sự kiện một lần nhưng ảnh hưởng hàng triệu người; dữ liệu y tế của họ bị đặt trong tình trạng không rõ ràng |
| Nhóm yếu thế (người cao tuổi, người không thành thạo công nghệ) nhận đề xuất sai vì diễn đạt triệu chứng không tốt bằng chatbot | Người cao tuổi, người có ngôn ngữ không phải tiếng Anh | **Bias / Fairness** | **Model + UX** (chatbot được tối ưu cho người trẻ, thành thạo công nghệ, tiếng Anh tốt) | Nhóm dễ bị tổn thương nhất nhận kết quả tệ nhất — bất bình đẳng tiếp cận y tế | **Injury + Dignity loss** | **High** | **Medium** | **Medium** | **High** | Pattern phổ biến: AI healthcare hoạt động tốt nhất cho nhóm đã có lợi thế sẵn |

---

## Tổng hợp Harm Map

| Yếu tố | Mức | Lý do |
|--------|-----|-------|
| **Severity tổng thể** | Critical | Escalation failure trong cấp cứu = hậu quả không thể đảo ngược |
| **Scale** | High | Hàng triệu người dùng; triển khai đa quốc gia |
| **Probability** | High | Semigran et al. đã đo lường: 43% ca khẩn cấp bị triage sai trong nhóm symptom checkers |
| **Frequency** | High | Xảy ra mỗi lần người dùng dùng app để hỏi triệu chứng nghiêm trọng |

## Failure mode chủ đạo

**Escalation failure** là failure nguy hiểm nhất: AI không nhận ra khi nào cần "leo thang" khẩn cấp — nói người dùng "về nhà nghỉ ngơi" khi họ đang có dấu hiệu nhồi máu cơ tim. Đây là layer **Model** kết hợp **UX**.

**Over-reliance** được khuếch đại bởi marketing: Babylon tích cực định vị mình như "bác sĩ trong điện thoại", khuyến khích người dùng bỏ thói quen gặp bác sĩ thật. Đây là failure ở layer **Safety** (thiếu disclosure) và **UX** (thiết kế hướng thay thế, không hỗ trợ).

**Scale + Irreversibility** là tổ hợp đặc biệt nguy hiểm: hàng triệu người dùng, quyết định cấp cứu, và không có cơ chế safety net — một công thức cho harm lớn.
