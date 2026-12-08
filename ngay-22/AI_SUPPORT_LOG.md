# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Industry Risk Snapshot (mục 2) | Claude (Claude Code) soạn bản nháp 4 dòng đánh giá theo gợi ý của docs/03 và slide | Chọn ngành Y tế, đọc lại từng dòng | Đối chiếu căn cứ pháp lý (QĐ 33/2026, NĐ 356/2025 Đ.4) với slide trang 34, 36; mức Cao là đánh giá của tôi, không phải phân loại pháp lý |
| Tìm case 1 và viết Brief Case | Claude gợi ý case Epic Sepsis Model, mở bài JAMA Internal Medicine và trích nguyên văn các con số, soạn nháp 7 mục | Đọc lại bài gốc trên jamanetwork.com, giữ lại các số đã có nguyên văn | Bỏ con số AUC do Epic tự công bố vì chưa đọc được nguyên văn trong bài; mọi số ở mục 5 đối chiếu với Abstract/Results của bài [1] |
| Harm Map case 1 | Claude soạn nháp 11 trường từ các số liệu đã kiểm ở Brief Case, tính tần suất theo ngày | Chọn failure mode, layer, mức Severity; đọc lại từng trường | Gỡ trích dẫn [1] khỏi ý "alert fatigue" vì chưa thấy câu nguyên văn trong bài; ghi rõ layer nào có căn cứ, layer nào là giả thuyết; tự tính lại 1 709/318 và 6 971/318 |
| Tìm và kiểm nguồn case 2, case 3 | Claude gợi ý case Optum (Science 2019) và chatbot Tessa của NEDA, mở Berkeley News, Vice, AI Incident Database và trích nguyên văn các con số | Đọc lại các trang nguồn, quyết định chọn case | Không mở được Science, PubMed, Nature, NPR, Wired nên **bỏ** các con số chỉ có ở đó (17,7%→46,5%, 200 triệu người, 84%); dùng số tương ứng có trên Berkeley News (18%→47%, hơn 100 triệu người) |
| Brief Case và Harm Map case 2, case 3 | Claude soạn nháp 7 mục và 11 trường | Chọn failure mode, layer, mức Severity | Ghi rõ tên Optum chỉ là cáo buộc trong AI Incident Database; ghi Probability và Frequency của Tessa là "Chưa đủ dữ liệu để đánh giá" vì nguồn không có tỷ lệ |
