# Tiêu chí video PCCT

Áp dụng theo yêu cầu của người dùng và đề cương đã duyệt. Hướng dẫn thi cũ chỉ lưu để tham khảo lịch sử.

- Video dài 10–13 phút, mục tiêu khoảng 12 phút, nhịp đọc cố định theo v01 là 214,4 từ/phút trung bình toàn bài kể cả nghỉ giữa cụm, khoảng 1.750–1.850 từ.
- Kịch bản v1 dự kiến 12:15, gồm 1.804 từ. Phần 2 và 3 dành tổng cộng 06:00 cho nguyên lý và cấu tạo.
- Giữ 8 phần theo thứ tự dưới đây. Mỗi cảnh có bảng 5 cột riêng, lời bình tự nhiên và chỉ dẫn hình khớp lời.

## Nội dung theo đề cương

| Nội dung phải trình bày | Cảnh v1 | Thời lượng dự kiến |
|---|---|---|
| Tên, lịch sử, đơn vị và tình trạng triển khai | S01.1–3 | 00:40 |
| Vật lý, tín hiệu và nguyên lý tái tạo | S02.1–6 | 03:15 |
| Cấu tạo, chức năng và liên hệ các bộ phận | S03.1–6 | 02:45 |
| Thu nhận, xử lý, tái tạo và hiển thị | S04.1–5 | 01:30 |
| Phân giải, tốc độ, chất lượng, liều, độ nhạy và đặc hiệu khi phù hợp | S05.1–4, đối chiếu S06.2 | 01:30 |
| Bệnh lý và ví dụ cụ thể | S06.1–4 | 01:15 |
| So sánh, lợi ích, hạn chế, chi phí và khả năng triển khai | S07.1–2 | 00:45 |
| Nghiên cứu, thách thức và triển vọng | S08.1–3 | 00:35 |

## Năm nhóm minh chứng

- [ ] Sơ đồ nguyên lý EID và PCD ở V02.1.
- [ ] Cấu tạo và kiến trúc hệ thống ở V03.2, V03.5.
- [ ] Ảnh thực nghiệm hoặc chẩn đoán ở V05.1, V06.1–5.
- [ ] Bảng so sánh định lượng V05.5 và đối chiếu ba kiến trúc V07.1.
- [ ] Ví dụ nghiên cứu cụ thể V06.6, tách khỏi ca minh họa V06.3.
- [ ] Từng hình có chú thích tiếng Việt, nguồn chính xác trong hồ sơ nội bộ và lời giải thích chỉ rõ vùng quan sát. Kiểm cả ô ảnh ghép, ký hiệu và thang đo.

## Kiểm tra bản xuất

- [ ] Theo [quy chuẩn chung](master_prompt.md) và [checklist từng batch](production_workflow.md), có phụ đề tiếng Việt hiển thị, SRT riêng, giọng Ngọc Huyền, không nhạc nền và không có dòng trích nguồn trên hình.

- [ ] Đo thời lượng toàn phim bằng FFprobe, gồm toàn bộ các cảnh. Điều chỉnh nhịp theo giọng thực tế.
- [ ] Kiểm chứng số liệu với tài liệu gốc. Ghi điều kiện đo, đối tượng nghiên cứu và giới hạn của phép so sánh.
- [ ] Dùng [bảng phối hợp hình ảnh](technology_stack.md#phối-hợp-hình-ảnh-theo-8-phần) để chọn cách thể hiện từng cảnh. Không dùng hình do AI tạo sinh.

Đối chiếu [kịch bản](../video_script/00_muc-luc.md) và [sổ nguồn](source_registry.md) trước khi đánh dấu.
