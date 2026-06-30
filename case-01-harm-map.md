# Harm Map Worksheet — Case 1: IBM Watson for Oncology

**Ngành:** Y tế / Health Assistant  
**Case:** IBM Watson for Oncology – Đề xuất điều trị ung thư không an toàn (2017)

---

## Harm Map

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Watson đề xuất phác đồ điều trị (ví dụ: bevacizumab) cho bệnh nhân có chống chỉ định rõ ràng | Bệnh nhân ung thư | **Harmful advice** | **Grounding** (training data là case giả định do chuyên gia MSK soạn, không phải hồ sơ bệnh nhân đa dạng thực tế) | Bác sĩ có thể áp dụng đề xuất sai → xuất huyết, biến chứng, tử vong tiềm năng | **Injury** | **Critical** | **Medium** | **Medium** | **Low** | Watson được training trên ~35M tài liệu nhưng case phức tạp (chống chỉ định kết hợp) không được cover đủ; 5/18 ca test nội bộ cho ra kết quả "unsafe" |
| Bác sĩ thiếu thời gian hoặc quá tin AI nên không kiểm tra lại đề xuất Watson | Bệnh nhân ung thư, bác sĩ | **Over-reliance** | **UX** (giao diện Watson không làm rõ độ tin cậy từng đề xuất; thiếu confidence score và disclaimer đủ mạnh) | Bác sĩ áp dụng mà không verify → bệnh nhân nhận điều trị không phù hợp | **Injury** | **Critical** | **Medium** | **Medium** | **Medium** | Bệnh viện được IBM marketing mạnh về khả năng Watson; áp lực workflow làm bác sĩ không review kỹ |
| Bệnh viện triển khai Watson toàn bộ không qua validation lâm sàng độc lập | Bệnh viện, hệ thống y tế, bệnh nhân | **Over-reliance** | **UX / Safety** (không có requirement external clinical validation trước khi go-live) | Tiêu tốn ngân sách lớn ($62M+), rủi ro pháp lý, tổn hại uy tín ngành AI y tế | **Opportunity loss** | **High** | **Medium** | **High** | **Medium** | IBM không công bố performance metrics độc lập trước khi bán; bệnh viện thiếu framework đánh giá AI lâm sàng |
| IBM marketing Watson ngang tầm "bác sĩ chuyên gia ung thư" | Hệ thống y tế, cộng đồng, nhà hoạch định chính sách | **Hallucination** (trong marketing, không phải model) → **Misinformation** | **UX / Safety** (thiếu quy trình disclosure thực tế vs. quảng cáo) | Kỳ vọng sai → đầu tư sai → chậm phát triển các giải pháp AI thực sự hữu ích | **Misinformation** | **High** | **High** | **High** | **High** | Pattern này lặp lại nhiều lần trong AI y tế: quảng cáo > thực tế |

---

## Tổng hợp Harm Map

| Yếu tố | Mức | Lý do |
|--------|-----|-------|
| **Severity tổng thể** | Critical | Điều trị ung thư sai có thể gây tử vong; không thể đảo ngược |
| **Scale** | Medium | Triển khai >50 bệnh viện nhưng mỗi ca là quyết định cá nhân; không phải lỗi hàng loạt tự động |
| **Probability** | Medium | Lỗi xuất hiện trong môi trường có kiểm tra bác sĩ; nhưng đã xảy ra trong test nội bộ |
| **Frequency** | Low–Medium | Xảy ra trong số ca phức tạp; bác sĩ giàu kinh nghiệm thường phát hiện; nhưng bệnh viện thiếu kinh nghiệm thì nguy cơ cao hơn |

## Failure mode chủ đạo

**Grounding failure** là gốc rễ: Watson được training trên case "textbook" do chuyên gia MSK soạn, không phải hồ sơ bệnh nhân đa dạng thực tế. Khi gặp case có bệnh nền phức tạp hoặc chống chỉ định chồng chéo, mô hình không có đủ nền tảng để xử lý đúng.

**Over-reliance** là layer thứ hai: hệ thống UX không làm rõ giới hạn của AI, khiến bác sĩ — đặc biệt tại bệnh viện ít kinh nghiệm — có xu hướng chấp nhận đề xuất mà không review kỹ.
