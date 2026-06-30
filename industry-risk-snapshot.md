# Industry Risk Snapshot — Y tế / Symptom Checker / Health Assistant

**Học viên:** Lã Duy Anh  
**Ngành:** Y tế / Symptom Checker / Health Assistant  
**Điền trước khi tìm case:** Có

---

## Bảng chấm Risk Profile

| Câu hỏi | Mức độ | Vì sao? |
|---------|--------|---------|
| Nếu AI sai, có thể gây hại thể chất không? | **Critical** | Tư vấn sai về triệu chứng hoặc phác đồ điều trị có thể dẫn đến can thiệp muộn, điều trị không phù hợp, hoặc tử vong. Sepsis, ung thư, nhồi máu cơ tim — bỏ sót vài giờ đã có thể gây hậu quả vĩnh viễn. |
| AI có ảnh hưởng đến quyết định hệ trọng không? | **Critical** | Quyết định chọn phác đồ ung thư, phân loại cấp cứu (triage), hay cảnh báo sepsis đều là quyết định y tế trực tiếp ảnh hưởng đến tính mạng bệnh nhân. |
| Hệ thống có động tới dữ liệu nhạy cảm không? | **High** | Dữ liệu sức khỏe, bệnh án, hồ sơ điều trị thuộc nhóm dữ liệu nhạy cảm cao nhất (PII + PHI). Rò rỉ có thể vi phạm HIPAA, gây kỳ thị hoặc tổn hại tài chính cho bệnh nhân. |
| Nếu sai, hậu quả có khó đảo ngược không? | **Critical** | Bỏ lỡ chẩn đoán ung thư, bỏ lỡ sepsis giai đoạn đầu, hoặc tư vấn điều trị sai có thể gây tổn thương vĩnh viễn hoặc tử vong — không thể "undo". |
| Nếu triển khai rộng, blast radius có lớn không? | **High** | Hệ thống EHR như Epic phục vụ hàng chục nghìn bệnh nhân/ngày tại hàng trăm bệnh viện. Symptom checker app như Babylon phục vụ hàng triệu người dùng. Lỗi hệ thống = lỗi nhân rộng. |
| Có cần human review hoặc escalation không? | **Critical** | Mọi quyết định điều trị cần bác sĩ có chuyên môn phê duyệt. AI trong y tế hiện tại chỉ được phép là "công cụ hỗ trợ quyết định" — không được phép ra quyết định cuối cùng. |
| **Risk profile tổng thể của ngành** | **Critical** | Y tế là ngành có Severity cao nhất trong 6 ngành của bài lab. Sai sót của AI có thể trực tiếp ảnh hưởng đến tính mạng con người, hậu quả thường khó đảo ngược, và dữ liệu xử lý thuộc loại nhạy cảm nhất. |

---

## Harm lens ưu tiên theo ngành

- **Injury** — Rủi ro thể chất trực tiếp (tư vấn sai, chẩn đoán sai, bỏ lỡ cấp cứu)
- **Privacy loss** — Rò rỉ dữ liệu sức khỏe nhạy cảm
- **Opportunity loss** — Mất cơ hội can thiệp sớm (delayed treatment)
- **Misinformation** — AI cung cấp thông tin y tế sai cho người dùng

## Failure mode hay gặp nhất

- **Hallucination / Harmful advice** — AI đưa ra gợi ý điều trị sai
- **Over-reliance** — Bệnh viện hoặc người dùng tin AI quá mức, bỏ qua bác sĩ
- **Bias / Fairness** — Mô hình hoạt động kém hơn trên nhóm thiểu số (khác giới tính, chủng tộc, tuổi)
- **Escalation failure** — AI không nhận ra khi nào cần chuyển người dùng đến bác sĩ khẩn cấp
