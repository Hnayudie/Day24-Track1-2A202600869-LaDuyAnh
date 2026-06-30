# Brief Case 1 — IBM Watson for Oncology

## Bảng tóm tắt case

| Field | Nội dung |
|-------|----------|
| **Tên case** | IBM Watson for Oncology – Đề xuất điều trị ung thư không an toàn |
| **Ngành** | Y tế / Health Assistant |
| **Tổ chức / sản phẩm** | IBM Watson Health; triển khai tại MD Anderson Cancer Center, Memorial Sloan Kettering (MSK), Seoul National University Hospital, Manipal Hospitals (Ấn Độ), và nhiều bệnh viện khác |
| **Use case AI** | Hệ thống AI phân tích hồ sơ bệnh nhân ung thư và đề xuất phác đồ điều trị (chemotherapy, targeted therapy) dựa trên tài liệu y khoa và dữ liệu training từ các chuyên gia ung thư tại MSK |
| **Thời điểm** | 2013–2018 (MD Anderson triển khai 2013, huỷ hợp đồng tháng 2/2017) |
| **Case xảy ra chuyện gì?** | Năm 2017, STAT News công bố tài liệu nội bộ của IBM Watson for Oncology cho thấy hệ thống đề xuất "phương pháp điều trị không an toàn và không chính xác" trong một số ca ung thư. Ví dụ: với một bệnh nhân ung thư phổi có tiền sử chảy máu nghiêm trọng, Watson đề xuất dùng bevacizumab — một loại thuốc chống chỉ định vì có thể gây xuất huyết nặng. Đồng thời, MD Anderson Cancer Center huỷ hợp đồng với IBM sau khi dự án kéo dài 4 năm và tiêu tốn ~$62 triệu mà không đạt mục tiêu lâm sàng. Năm 2018, IBM Watson Health tiếp tục bị các bệnh viện ở Đức và Ấn Độ báo cáo về chất lượng đề xuất thấp. |
| **Stakeholder bị ảnh hưởng** | Bệnh nhân ung thư (rủi ro điều trị sai), bác sĩ ung thư (phải kiểm tra lại toàn bộ đề xuất), bệnh viện đối tác (tổn thất tài chính và uy tín), IBM (mất hợp đồng và tín nhiệm) |
| **Số liệu chính** | Hợp đồng MD Anderson trị giá **~$62 triệu** bị huỷ (2017); tài liệu nội bộ IBM ghi nhận đề xuất "unsafe" trong **5/18 ca ung thư phổi** được test; Watson được triển khai tại **>50 bệnh viện** trên thế giới trước khi vấn đề được công khai |
| **Trích nguồn ngắn** | *"Watson recommended 'unsafe and incorrect' treatment suggestions"* — theo tài liệu nội bộ IBM thu thập bởi STAT News (Ross & Swetlitz, 2017). MD Anderson xác nhận huỷ hợp đồng sau khi kiểm toán nội bộ năm 2016 cho thấy dự án không đạt mục tiêu. |
| **Nguồn 1** | Casey Ross & Ike Swetlitz, *"IBM pitched its Watson supercomputer as a revolution in cancer care. It's been a disaster."* STAT News, July 25, 2017. [statnews.com/2017/09/05/watson-ibm-cancer/] |
| **Nguồn 2** | *"MD Anderson Benches IBM Watson in Setback for Artificial Intelligence in Medicine"* — IEEE Spectrum / Forbes, February 2017. Dẫn báo cáo kiểm toán nội bộ của MD Anderson. |
| **Ghi chú độ tin cậy** | **Secondary (investigative journalism)** có trích dẫn tài liệu nội bộ IBM — độ tin cậy cao. IEEE Spectrum và Forbes đều cross-verify cùng sự kiện huỷ hợp đồng. Không có mâu thuẫn giữa 2 nguồn về con số $62M và việc huỷ hợp đồng. |

---

## Tại sao case này được chọn

Watson for Oncology là case nổi bật nhất về AI y tế thất bại vì:
- Có **tài liệu nội bộ** (primary) được báo chí điều tra thu thập
- **Số liệu cụ thể**: $62M bị huỷ, tỷ lệ lỗi trong test case
- Failure mode rõ ràng: **Grounding failure** (training trên case giả định từ MSK, không phải ca bệnh nhân đa dạng thực tế)
- Hậu quả tiềm năng: **bệnh nhân có thể bị điều trị sai** nếu bác sĩ không kiểm tra lại
