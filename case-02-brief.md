# Brief Case 2 — Epic Sepsis Prediction Model

## Bảng tóm tắt case

| Field | Nội dung |
|-------|----------|
| **Tên case** | Epic Sepsis Prediction Model – Hiệu suất thực tế thấp hơn nhiều so với công bố |
| **Ngành** | Y tế / Health Assistant (AI tích hợp trong EHR) |
| **Tổ chức / sản phẩm** | Epic Systems Corporation; nghiên cứu đánh giá thực hiện tại University of Michigan Health System (Michigan Medicine) |
| **Use case AI** | Mô hình Machine Learning nhúng trong phần mềm EHR (Electronic Health Records) của Epic, tự động phân tích dữ liệu bệnh nhân nội trú (vital signs, lab results, medication) và tạo cảnh báo (alert) khi phát hiện nguy cơ sepsis cao, để y tá và bác sĩ can thiệp sớm |
| **Thời điểm** | 2018–2020 (giai đoạn thu thập dữ liệu nghiên cứu); nghiên cứu công bố tháng 1/2021 |
| **Case xảy ra chuyện gì?** | Nghiên cứu độc lập của Wong et al. (2021, JAMA Internal Medicine) phân tích 38,455 bệnh nhân tại University of Michigan Health System phát hiện: mô hình Epic Sepsis Prediction chỉ phát hiện đúng **18% số ca sepsis thực tế** (sensitivity = 18.3%). Đồng thời, tỷ lệ false positive rất cao — cứ 1 cảnh báo đúng thì có khoảng 12 cảnh báo sai. Hệ quả: nhân viên y tế bị "alert fatigue" (mệt mỏi vì quá nhiều cảnh báo sai) và bắt đầu bỏ qua cả những cảnh báo đúng — tạo ra nguy cơ ngược, khiến bệnh nhân sepsis thật không được can thiệp kịp thời. Nghiên cứu kết luận mô hình "failed to identify the majority of sepsis cases." |
| **Stakeholder bị ảnh hưởng** | Bệnh nhân nội trú có nguy cơ sepsis, y tá và điều dưỡng (chịu alert fatigue), bác sĩ cấp cứu/ICU, bệnh viện triển khai Epic |
| **Số liệu chính** | **38,455 bệnh nhân** được phân tích; **7,984 ca sepsis** thực tế; mô hình chỉ phát hiện **1,461/7,984 ca** (18.3% sensitivity); tỷ lệ false positive: ~**67%** trong tổng số alert; ~**12 false alerts** trên mỗi 1 true positive alert |
| **Trích nguồn ngắn** | *"Of 7,984 sepsis events, the model identified 1,461 (18%) with high-risk alerts. … For every true positive, there were approximately 12 false positives."* — Wong et al., JAMA Internal Medicine, 2021 |
| **Nguồn 1** | Wong A, Otles E, Donnelly JP, et al. *"External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients."* JAMA Intern Med. 2021;181(8):1065–1070. doi:10.1001/jamainternmed.2021.2626 |
| **Nguồn 2** | Sendak MP et al. *"Real-World Integration of a Sepsis Deep Learning Technology Into Routine Clinical Care: Implementation Study."* JMIR Med Inform. 2020 Jul; 8(7):e15182. (Cross-reference về vấn đề alert fatigue khi triển khai AI sepsis tại Duke Health) |
| **Ghi chú độ tin cậy** | **Primary source** — peer-reviewed, published in JAMA Internal Medicine (top-tier medical journal). Nghiên cứu có quy mô lớn (38,455 bệnh nhân). Nguồn 2 hỗ trợ bằng evidence thực tế triển khai tại bệnh viện khác. Không có mâu thuẫn giữa 2 nguồn. |

---

## Tại sao case này được chọn

Epic Sepsis Model là case đặc biệt vì:
- Đây là **nghiên cứu peer-reviewed trên JAMA** — nguồn primary mạnh nhất
- **Số liệu cụ thể và rõ ràng**: 18.3% sensitivity, 12:1 false positive ratio
- Mô hình được triển khai **tại hàng trăm bệnh viện** — scale rất lớn
- Failure mode là **model performance gap** (benchmark khác xa real-world) kết hợp với **alert fatigue** — pattern phổ biến trong AI y tế
- Epic không công bố code hoặc methodology → các bệnh viện không thể tự đánh giá
