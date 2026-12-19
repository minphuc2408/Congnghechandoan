# PCCT-HUST · Quy tắc làm việc

## Khi tiếp nối dự án

- Trao đổi bằng tiếng Việt. Đọc mục **Bàn giao hiện tại** trong [context.md](context.md), sau đó kiểm tra tệp liên quan trên đĩa. Dùng skill `$resume-pcct-hust` nếu có và phù hợp với yêu cầu mới nhất.
- Bắt đầu từ [mục lục kịch bản](video_script/00_muc-luc.md). Tra [yêu cầu](knowledge/requirements.md) để kiểm tra thời lượng và nội dung. Chỉ đánh dấu đã duyệt khi người dùng xác nhận đúng sản phẩm và phiên bản.
- Khi được hỏi tiến độ, chỉ đọc và báo cáo. Không tự dựng, sửa, nộp hoặc phát hành.

## Phạm vi ghi

- **Toàn bộ `presentation_for_codex/` chỉ đọc**, kể cả tệp ẩn, dependencies, TTS và phim cũ. Không thay đổi, thêm, xóa, di chuyển, cài đặt, ghi cache hay chạy lệnh có thể ghi vào đó. Không dùng đường dẫn liên kết để ghi gián tiếp. Có thể đọc giọng mẫu và tham khảo mã.
- Giữ nguyên nguồn trong `ct_notes/`, `pcct_notes/`, `Document/` và `paper/`. Đọc [sổ nguồn](knowledge/source_registry.md) và đối chiếu tài liệu gốc. Giữ bản gốc và các chỉnh sửa thủ công.
- Kịch bản mới nằm ở `video_script/`. Khi được giao dựng, ghi sản phẩm mới trong `video/` theo [quy trình](knowledge/production_workflow.md). Chỉ tạo `download/` khi có nhu cầu và đã được duyệt tải ngoài.
- Dùng PowerShell với `-LiteralPath` cho đường dẫn chứa dấu ngoặc vuông. Kiểm tra đích ghi và thư mục làm việc của công cụ trước khi chạy.

## Nhịp đọc cố định cho Codex

- `PCCT_NARRATION_WPM = 214.4` theo v01, tính toàn bài kể cả nghỉ giữa cụm. Đếm từ theo khoảng trắng trên lời bình gốc. Không ép từng cảnh về cùng tốc độ. Giữ giọng Ngọc Huyền, phát WAV ở 1,0×. Chỉ đổi chuẩn khi người dùng yêu cầu.
- Khi lời trùng v01, dùng lại WAV v01 và mốc âm thanh tương ứng cho bản dựng mới. Khi lời thay đổi, bám nhịp v01, đo lại theo [quy trình](knowledge/production_workflow.md). Không chạy bộ căn thời lượng v02/v03 để tạo nhịp mới. Báo người dùng audit nếu lệch thời lượng hoặc cần đổi tốc độ.
- S01.2 và S01.3 chỉ dùng ảnh chụp theo [hồ sơ ảnh](download/media_sources.md), không dùng mô phỏng.

## Mốc duyệt và hình ảnh

1. Đề cương → duyệt trước khi viết lời bình. Viết theo đợt nhỏ, mỗi cảnh một bảng 5 cột, giữ mã S và V.
2. Chờ chốt toàn bộ storyboard trước khi trích xuất hoặc tải hình ở Bước 3. Không xem duyệt tài liệu quản lý là duyệt kịch bản.
3. Ưu tiên hình nội bộ. Dùng chú thích tiếng Việt và lưu nguồn trong hồ sơ nội bộ, không thêm thanh nguồn lên video, dẫn người xem tới đúng chi tiết trong lời bình. Phân biệt mô hình, phantom, ảnh bệnh nhân và số liệu nghiên cứu. Không dùng ảnh trang trí hoặc hình do AI tạo sinh.
4. Với phim mới, dùng mã cảnh và timeline của đúng phiên bản. Chỉ dựng lại phần bị ảnh hưởng rồi ghép khi có yêu cầu. Tham khảo [công nghệ](knowledge/technology_stack.md).

## Khi được yêu cầu dựng một cảnh

Áp dụng [Master Prompt v2.0](knowledge/master_prompt.md). Dùng Clinical Studio Light trên nền machine-cutaway-3d, VieNeu-TTS offline giọng Ngọc Huyền, phụ đề tiếng Việt bắt buộc trong MP4 và SRT riêng, không nhạc nền. SFX chỉ khi yêu cầu. Chỉ dựng batch được giao, bảo toàn phiên bản đã duyệt.

Tra mã cảnh trong storyboard và [bảng phối hợp hình ảnh](knowledge/technology_stack.md#phối-hợp-hình-ảnh-theo-8-phần). Với animation, dùng skill `$explainer-video` khi phù hợp. Nếu người dùng chưa chỉ định mẫu, tự chọn theo nội dung, đọc STYLE.md và xem demo của mẫu trong repo cục bộ. Giữ yêu cầu riêng của cảnh, nguồn khoa học và phạm vi ghi. Không yêu cầu người dùng nhắc lại tên skill, đường dẫn repo hay template.

## Bàn giao

Sau thay đổi đáng kể, quyết định mới hoặc khi phải dừng giữa chừng, cập nhật **Bàn giao hiện tại** nếu được phép ghi. Nêu ngày, phiên bản, đường dẫn, kết quả kiểm tra, việc còn mở và bước tiếp theo. Khi thay cấu trúc hoặc lệnh dựng, cập nhật hướng dẫn tương ứng. Không ghi bí mật hay nhật ký chat.

## Quy tắc kỹ thuật

- Follow existing project structure, coding style, conventions, and naming.
- Preserve working code; no unauthorized changes or refactoring.
- Do not create files, write tests, or run Java unless explicitly requested.
- If `.codegraph/` exists, use CodeGraph before searching or reading code.
- Prefer `codegraph_explore` (MCP); fallback to `codegraph explore "query"` (CLI).
- If CodeGraph is unavailable or unindexed, use standard code search.
- Make only necessary, minimal changes within the requested scope.
