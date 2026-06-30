# Bảng So Sánh Risk Profile Giữa Các Ngành — Cả Bàn

---

## Bảng so sánh các ngành

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
|-------|-----------------|------------------------|----------------------|----------------------|---------|
| **HR / Tuyển dụng** | Opportunity loss, Dignity loss | Bias / Fairness (lọc CV theo giới tính, chủng tộc, tuổi); Over-reliance (HR bỏ qua candidate bị AI loại mà không review) | Model (training data lịch sử đã có bias); UX (thiếu appeal process, thiếu explanation) | **High** | Không gây hại thể chất trực tiếp nhưng ảnh hưởng cơ hội sống của cá nhân, mang tính hệ thống và lặp lại mỗi chu kỳ tuyển dụng; rủi ro pháp lý rõ ràng (Equal Employment Opportunity) |
| **Giáo dục / AI Tutor** | Misinformation, Over-reliance | Hallucination (giải sai, giải thích thiếu chính xác); Sycophancy (khen bài làm sai để giữ tương tác) | Model (hallucination); UX (thiếu cơ chế verify, thiếu điều hướng học sinh kiểm tra lại) | **Medium–High** | Harm tích lũy chậm, khó phát hiện ngay; ảnh hưởng lớn nhất với học sinh thiếu supervision; không gây hại thể chất nhưng xói mòn tư duy phản biện và chất lượng học dài hạn |
| **Y tế / Symptom Checker / Health Assistant** | Injury, Opportunity loss (delayed care) | Harmful advice, Escalation failure, Over-reliance | Model (performance gap thực tế vs benchmark); UX (thiếu escalation path rõ ràng) | **Critical** | Harm thể chất trực tiếp; hậu quả không đảo ngược (bỏ sót ung thư, sepsis, cấp cứu); dữ liệu nhạy cảm nhất; scale lớn (EHR hàng nghìn bệnh viện, app hàng triệu người dùng) |
| **Mobility / Autonomous Driving** | Injury (thể chất, tử vong), Privacy loss | Escalation failure (xe không nhận ra khi cần trả lại quyền kiểm soát); Bias (nhận diện người đi bộ kém hơn với da tối, điều kiện ánh sáng thấp) | Model (perception error, edge case); Safety (fail-safe chưa đủ robust) | **Critical** | Harm thể chất tức thì và không thể đảo ngược; tốc độ cao = thời gian phản ứng gần 0; dù scale hiện tại còn thấp (số xe autonomous ít), mỗi incident đều nghiêm trọng và lan rộng về mặt truyền thông / pháp lý |
| **Media / News / Social / Political Assistant** | Misinformation, Manipulation (xã hội) | Hallucination (tạo tin giả thuyết phục, trích dẫn nguồn không tồn tại); Misuse / Jailbreak (tạo propaganda, deepfake chính trị) | Model + Grounding (thiếu fact-grounding); Safety (guardrail yếu với nội dung chính trị) | **High–Critical** | Scale cực lớn (hàng tỷ người dùng); Severity với từng cá nhân ở mức trung bình nhưng cộng gộp thành harm xã hội rất lớn; ảnh hưởng bầu cử, niềm tin công chúng — hậu quả kéo dài nhiều năm và khó đảo ngược ở cấp độ xã hội |
| **Content Creator** | Misinformation, Privacy loss, Dignity loss | Misuse / Jailbreak (deepfake, synthetic media giả mạo người thật); Bias (nội dung phân biệt đối xử, stereotype); Hallucination (facts sai trong nội dung publish) | Model; Safety (thiếu guardrail synthetic media và watermark bắt buộc) | **Medium–High** | Copyright và reputation harm phổ biến; deepfake cho phép tạo nội dung xâm phạm nhân phẩm cá nhân cụ thể; harm tập trung ở người bị nhắm đến; hậu quả với cá nhân có thể nghiêm trọng (tâm lý, nghề nghiệp) |

---

## Câu hỏi thảo luận

| Câu hỏi | Ngành | Lý do |
|---------|-------|-------|
| Ngành nào có Severity tiềm năng cao nhất? | **Mobility** và **Y tế** (đồng hạng) | Cả hai đều gây harm thể chất trực tiếp, không thể đảo ngược. Mobility: tử vong trong vài giây. Y tế: tử vong trong vài giờ đến vài ngày nếu bỏ sót. |
| Ngành nào có Scale tiềm năng lớn nhất? | **Media / News / Social** | Hàng tỷ người dùng mạng xã hội. Một model AI tạo misinformation có thể lan đến hàng triệu người trong vài giờ. |
| Ngành nào có Probability hoặc Frequency cao nhất? | **Giáo dục** và **Media** | Hallucination xảy ra mỗi lần AI tutor trả lời câu hỏi phức tạp. Misinformation từ AI trên social media xuất hiện liên tục mỗi ngày. |
| Ngành nào xử lý dữ liệu nhạy cảm rõ nhất? | **Y tế** | PHI (Protected Health Information) là loại dữ liệu được bảo vệ chặt nhất về mặt pháp lý. Tiếp theo là HR (hồ sơ nhân sự) và Media/Social (hành vi, quan điểm chính trị). |
| Ngành nào cần human-in-the-loop rõ nhất? | **Y tế** và **Mobility** | Cả hai đều có hậu quả thể chất trực tiếp — không thể để AI ra quyết định cuối cùng mà không có human review/override. HR cũng cần vì rủi ro pháp lý về phân biệt đối xử. |
| Ngành nào cần bar "được ship" cao nhất? | **Mobility > Y tế > Media** | Mobility: một bug = tử vong tức thì → validation cực kỳ nghiêm ngặt. Y tế: cần clinical trial tương đương thuốc mới. Media: harm tích lũy, cần bar cao nhưng thấp hơn hai ngành trên. |

---

## Tổng hợp ngắn — Risk profile giữa các ngành

Sáu ngành trong bài lab chia thành ba nhóm rủi ro rõ ràng:

**Nhóm Critical** — Mobility và Y tế: Cả hai đều có khả năng gây harm thể chất trực tiếp và không thể đảo ngược. Điểm khác biệt: Mobility gây hại trong vài giây (tốc độ + va chạm) còn Y tế gây hại trong vài giờ đến vài ngày (bỏ sót chẩn đoán, can thiệp muộn). Failure mode chủ đạo là Escalation failure và Model performance gap. Cả hai đều bắt buộc cần human-in-the-loop và bar ship cao nhất.

**Nhóm High** — Media/Social và HR: Media nguy hiểm vì blast radius — một nội dung sai đến hàng tỷ người, hậu quả xã hội lan rộng và khó đảo ngược ở cấp độ tập thể. HR nguy hiểm vì bias hệ thống ảnh hưởng cơ hội sống của cả một nhóm người, lặp lại mỗi chu kỳ tuyển dụng và có rủi ro pháp lý rõ ràng. Failure mode chủ đạo là Bias/Fairness và Misuse.

**Nhóm Medium–High** — Giáo dục và Content Creator: Harm thường tích lũy chậm và ít irreversible hơn ở cấp độ cá nhân, nhưng không được bỏ qua. Giáo dục có impact dài hạn đến chất lượng tư duy của cả thế hệ; Content Creator có harm tập trung ở cá nhân bị nhắm đến với deepfake và synthetic media.

**Pattern chung xuyên suốt cả 6 ngành**: Ba failure mode lặp lại nhiều nhất là **(1) Bias/Fairness trong training data**, **(2) Over-reliance do UX không đủ warning và escalation path**, và **(3) thiếu external validation độc lập trước khi ship**. Giải quyết ba điểm này là ưu tiên cross-industry quan trọng nhất.
