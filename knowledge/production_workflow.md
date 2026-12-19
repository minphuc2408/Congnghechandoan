# Sản xuất video PCCT

[Trạng thái hiện tại](../context.md) · [Công cụ](technology_stack.md) · [Sổ nguồn](source_registry.md)

## Thứ tự thực hiện

1. **Đề cương.** Giữ 8 phần và 6 phút trọng tâm nguyên lý, cấu tạo của bản chuyên sâu. Xem [tiêu chí video](requirements.md).
2. **Storyboard.** Dùng [mục lục](../video_script/00_muc-luc.md), đọc theo đợt 01–02, 03–04, 05–08. Góp ý theo mã S. Khi sửa lời bình, kiểm lại số từ, thời gian và hình tương ứng. Chờ duyệt toàn bộ trước Bước 3.
3. **Tài nguyên.** Sau khi chốt kịch bản, đối chiếu caption gốc với trang PDF, ô ảnh và credit, rồi trích hình hoặc ghi tọa độ theo yêu cầu. Ưu tiên nguồn tại chỗ. Chỉ tải ngoài nếu thiếu, được duyệt và có nguồn phù hợp. Khi đó ghi URL, tác giả, quyền sử dụng và chú thích vào `download/media_sources.md`.
4. **Âm thanh khi được giao dựng.** Đọc giọng mẫu từ vùng bảo vệ. Tách lời theo Sxx.y, chuẩn hóa cách đọc tên riêng, viết tắt và đơn vị trong bản dùng cho TTS. Giữ số liệu khớp storyboard. Đo từng WAV, nghe chỗ nối và khoảng nghỉ, lập timeline thực. Khóa nhịp đọc theo v01 ở 214,4 từ/phút toàn bài theo [AGENTS.md](../AGENTS.md). Tính bằng 60 × tổng số từ gốc / tổng số giây WAV lời bình, gồm nghỉ giữa cụm, loại phần giữ hình riêng. Dùng lại WAV v01 cho lời trùng, phát 1,0×. Cảnh đổi lời dùng nhịp tự nhiên theo v01, đo và báo kết quả. Không ép WAV vào số giây của storyboard bằng atempo. Các script pilot_v02.py và voice_v03.py chỉ áp dụng cho phiên bản cũ. Báo người dùng audit trước khi đổi nhịp hoặc phân bổ thời gian xem hình để đạt 10–13 phút.
5. **Hình và phụ đề.** Đặt mốc theo câu nói. Dùng hình 3D cho cơ chế, Canvas cho sơ đồ và ảnh gốc cho lâm sàng. Giữ nguồn nội bộ, bảo toàn mũi tên và thang đo. Tạo phụ đề theo thời gian thật. Ghi dữ liệu trung gian, cache và đầu ra bên ngoài vùng bảo vệ.
6. **Dựng và ghép.** Kiểm tra trình duyệt, WebGL và bộ mã hóa trước khi chạy toàn bộ. Render theo mã cảnh. Khi sửa, dựng lại cảnh bị ảnh hưởng và cập nhật các mốc sau nếu thời lượng đổi. Giữ đầu ra theo phiên bản.
7. **Nghiệm thu.** Kiểm thời lượng, độ phân giải, tốc độ khung hình và các luồng bằng FFprobe. Xem lại hình, nghe giọng, rà phụ đề, đơn vị, vùng chỉ dẫn, nguồn và khung chuyển. Đo toàn bộ bản xuất. Ghi rõ bản xuất, bản đã duyệt và việc còn mở.

## Nơi ghi của dự án mới

| Đường dẫn tương đối từ gốc | Nội dung |
|---|---|
| `video/assets/figures/` | Hình gốc đã được chọn, đặt tên theo mã V và số Figure |
| `video/assets/models/`, `video/assets/fonts/` | Mô hình và phông chữ có quyền sử dụng |
| `video/audio/narration/`, `video/audio/timeline/` | Giọng từng cảnh và thời gian đo từ WAV |
| `video/engine/` | Mã dựng dùng chung khi phát triển |
| `video/scenes/S01/` đến `video/scenes/S08/` | Mã nguồn theo phần, ví dụ cảnh S02.4 thuộc S02 |
| `video/subtitles/` | Phụ đề theo bản phim |
| `video/renders/`, `video/final/` | Bản dựng từng cảnh và phim ghép, tách khỏi mã nguồn |

**Giới hạn ghi** · Không ghi vào `presentation_for_codex/`, kể cả khi script tham khảo chọn thư mục đó làm mặc định. Dùng thư mục làm việc và đích xuất của dự án mới. Bản thử S02.3 độc lập có trước quy chuẩn mới.

## Quy ước cho từng batch

Đọc [Master Prompt v2.0](master_prompt.md) và [công cụ](technology_stack.md). Ví dụ “Dựng S03.2” tương ứng `video/scenes/S03/p03_b02/`. Một cảnh Sxx.y ứng với pxx_byy, thêm _a, _b nếu cần tách nhỏ. Mã V giữ nguyên theo storyboard. Chỉ dựng batch được giao rồi dừng chờ duyệt.

### Cấu trúc và phiên bản

- [Engine](../video/engine/README.md) dùng `design` giữ token, `theme` quản lý vật liệu và đèn, `camera` đặt góc nhìn, `audio` tra cue theo frame. Bốn tầng trong `components` là macro, detector, physics và hud. Nhập các factory từ `components/index.js`. Không viết lại hình học trong batch.
- Trong mỗi batch, `manifest.json` lưu mã S, mã V và chế độ, phiên bản thiết kế, thành phần và phiên bản, giọng, thời lượng, trạng thái, khung đầu và cuối. Các ánh xạ hình ban đầu là đề xuất, kiểm lại trước khi dựng. Đường dẫn dữ liệu trong manifest tính từ gốc dự án.
- Khi triển khai, thêm `index.html`, `scene.js` và `cues.json`. Lưu cue theo giây tính từ đầu batch, gồm id, start, end, text, target, camera và action. Dùng cùng timeline cho phụ đề, camera và animation. Câu dài có thể tách thành nhiều cue.
- Lưu render vào `video/renders/Sxx/pxx_byy/vNN/`. Mỗi lần xuất lưu bản chụp manifest, cue và phiên bản code, font, cấu hình dùng chung đủ để dựng lại. Không ghi đè bản đã duyệt. Ghi trạng thái planned → draft → review → approved theo xác nhận thực tế.
- Trước khi đổi model, tìm manifest sử dụng model đó. Khóa phiên bản theo batch. Nếu thay đổi không tương thích, tạo phiên bản mới và giữ bản cũ. Không tự dựng lại batch đã duyệt.

### Âm thanh và phụ đề

1. Dùng VieNeu-TTS v3 Turbo offline với [mẫu Ngọc Huyền](../presentation_for_codex/tts/06%20-%20Ngọc%20Huyền.wav). Dùng Python ThreadStudio theo [hướng dẫn](technology_stack.md). Giữ WAV gốc, không chạy script cũ trong vùng bảo vệ. Dùng bản thu hoàn chỉnh nếu được chỉ định cho cảnh.
2. Đo WAV bằng FFprobe. Nghe đánh dấu cụm từ hoặc căn chỉnh tự động rồi nghe lại. Đặt thời điểm hiện chú thích đúng từ khóa. Không chia đều theo số từ. Phụ đề dùng chính tả chuẩn của storyboard, giữ đơn vị và thuật ngữ thay vì cách phiên âm cho TTS.
3. Đồng nhất duration của stage, window.EXPLAINER_META và window.DUR nếu có. Renderer lấy window.DUR trước. Làm tròn lên theo số khung để bao hết câu cuối. Xem lại đầu và cuối vì ghép với -shortest có thể cắt luồng dài hơn.
4. Dùng render-video.mjs với --audio trỏ WAV đã chuẩn bị. Không dùng TTS mặc định hoặc tự thêm nhạc khi ghép. Không nhạc nền, SFX chỉ khi yêu cầu. Xuất SRT UTF-8 riêng và hiển thị phụ đề trong MP4 đúng một lần. Tối đa hai dòng, không che vùng giải phẫu hoặc đồ thị.
5. Ghi camera, tiêu điểm, zoom, vị trí và độ mở vật thể vào entry/exit. Ưu tiên nối bằng cùng góc nhìn hoặc match cut. Không tự thêm intro, outro, fade đen hay khoảng lặng. Mỗi chuyển tiếp do một phía xử lý. Khi ghép, dịch cue theo thời lượng thực.

### Nghiệm thu từng batch

- [ ] Đúng câu thoại, cấu tạo, hướng vật lý, số liệu, đơn vị, Figure và ô ảnh. Lưu nguồn trong hồ sơ, không thêm thanh nguồn trên khung hình.
- [ ] Đúng Clinical Studio Light, không cháy sáng, không xuyên vật thể ngoài chủ đích. Nhãn bám đúng điểm. Chạy readcheck cả ngang và dọc trước khi xuất. Kiểm tra trực quan các khung đầu, giữa, cuối và lúc chuyển động mạnh.
- [ ] Đúng giọng, rõ đầu cuối câu, không nhạc, không đổi tốc độ ngoài yêu cầu. Đủ phụ đề tiếng Việt, đúng dấu và nhịp. Kiểm tra cả MP4 và SRT.
- [ ] Preview có thể dùng 960×540. Bản chính 16:9, 1920×1080, 30 fps CFR, H.264, yuv420p, Rec.709, AAC 48 kHz. Chỉ dùng NVENC sau khi kiểm chứng, dự phòng libx264. Kiểm tra bằng FFprobe, chuyển mã có kiểm soát nếu renderer chưa đáp ứng.
- [ ] Không có khung đen hoặc đứng bất thường. Kiểm tra đoạn nối, phiên bản component và tệp bàn giao. Đánh dấu review để chờ duyệt.
