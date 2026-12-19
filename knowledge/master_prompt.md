# PCCT · Master Prompt v2.0

Áp dụng cho từng batch của phim 10–13 phút, gồm 8 phần và 33 cảnh. Đọc [bàn giao](../context.md), [storyboard](../video_script/00_muc-luc.md), [sổ nguồn](source_registry.md) và [quy trình](production_workflow.md). Giữ nguyên lời bình đã chốt. Chỉ làm batch được yêu cầu, dừng để người dùng xem trước khi chuyển batch. Giữ nguyên `presentation_for_codex/` ở chế độ chỉ đọc.

## Đầu vào một lần dựng

Người dùng có thể chỉ gửi “Dựng S01.1”. Tra mã S, hình V, lời bình, chỉ dẫn và thời lượng dự kiến. Tự ánh xạ S01.1 thành p01_b01. Ưu tiên điều chỉnh riêng của người dùng cho batch. Nếu yêu cầu chỉ lập kế hoạch, dừng trước khi tạo mã hoặc render.

- Dùng skill `$explainer-video`. Tham khảo [STYLE.md](../explainer-video/styles/machine-cutaway-3d/STYLE.md) và [demo](../explainer-video/styles/machine-cutaway-3d/demo/index.html). Viết phần tùy chỉnh trong `video/`, giữ nguyên repo gốc.
- Dùng **VieNeu-TTS v3 Turbo offline** với [giọng Ngọc Huyền](../presentation_for_codex/tts/06%20-%20Ngọc%20Huyền.wav). Đây là giọng tham chiếu. Nếu người dùng chỉ định bản thu hoàn chỉnh riêng cho cảnh, dùng trực tiếp bản thu đó. Không tự chuyển sang Edge-TTS.
- Khóa nhịp v01 theo [AGENTS.md](../AGENTS.md) ở 214,4 từ/phút trung bình toàn bài. Giữ tốc độ phát 1,0×. Dùng lại WAV v01 nếu lời trùng. Với S01.2 và S01.3, dùng [ảnh chụp](../download/media_sources.md) thay cho mô hình 3D.
- **Bắt buộc có phụ đề tiếng Việt hiển thị trong MP4** và lưu SRT riêng. Không nhạc nền. SFX chỉ khi được yêu cầu. Không thêm dòng nguồn, tên tác giả, DOI hoặc thanh trích dẫn trên màn hình. Giữ mã nguồn nghiên cứu trong hồ sơ nội bộ.

## Clinical Studio Light

Lấy [cấu hình v1](../video/engine/design/tokens.json) làm chuẩn chung. Không sao chép màu riêng vào từng cảnh. Dùng quy ước màu kèm ký hiệu, đường nét hoặc nhãn để phân biệt các tín hiệu.

1. **Mặt cắt.** Kế thừa bố cục, chuyển động camera và nhãn bám vật thể của machine-cutaway-3d. Thay hình học cơ khí của demo bằng mô hình PCCT dựa trên tài liệu. Mặt cắt đặc cạnh vỏ bán trong suốt, tách chuyển động tháo lớp khỏi chuyển động vận hành.
2. **Nền và lớp phủ.** Đồng bộ màu nền của stage, Canvas, WebGL, gradient, vignette, khung chuyển, đường dẫn nhãn, đồ thị, viền và bóng. Dùng trắng ngà tới trắng, lưới mảnh tùy nhu cầu. Không để viền đen, lớp phủ tối hay nháy đen lúc chuyển cảnh. Giữ nguyên mức xám có ý nghĩa trên ảnh CT.
3. **Ánh sáng.** Dùng nguồn chính mềm phía trên lệch trái, bù sáng phía đối diện và ánh viền sau. Khởi điểm tương đối 1 / 0,5 / 0,3. Dùng ánh sáng môi trường vừa phải, bóng tiếp xúc mềm và che khuất môi trường nhẹ. Chỉnh phơi sáng, phản xạ và độ nhám cho từng vật liệu. Kiểm tra phần sáng nhất của kim loại, biên vỏ trắng, ranh giới bán dẫn và điện cực ở cả góc toàn và cận.
4. **Bố cục 1080p.** Tiêu đề trên, vật thể ở trung tâm hoặc lệch trái, nhãn và công thức ở vùng trống bên cạnh. Chừa biên 5% và 17% dưới cho phụ đề tối đa hai dòng trên nền sáng, không dành hàng cho nguồn. Chiếu điểm neo từ tọa độ cục bộ lên màn hình ở từng khung. Nhãn không che cấu trúc đang giải thích. Dùng hàm chữ của stage để readcheck nhận diện. Kiểm tra font và dấu tiếng Việt sau khi nạp, bố trí lại cho khung dọc.
5. **Chuyển động.** Tất cả trạng thái tính từ thời gian t, dùng seed cố định, không dùng đồng hồ hệ thống, ngẫu nhiên từng khung hoặc cộng dồn theo số lần render. Dùng easing mượt cho camera và nhãn. Các khoảng dưới đây tính bằng giây và được căn theo lời đọc.

| Hiện nhãn | Nhấn điểm | Đổi tiêu điểm | Tiến camera | Tách lớp | Giữ quan sát |
|---|---|---|---|---|---|
| 0,25–0,45 | 0,3–0,6 | 0,6–1,2 | 1,2–2,5 | 1,5–3 | 1,5–4 |

## Thư viện dùng chung

Dùng [15 component theo hợp đồng](../video/engine/components/types.ts) qua props. Tra [ma trận và cách tích hợp](../video/engine/README.md) trước khi viết batch. Dùng lại hình học, đồ thị và hàm seek theo frame tuyệt đối. Chỉ phát triển phần chi tiết khi cảnh cần đến nó. Giữ góc camera và vị trí cuối để nối cảnh.

| Nhóm | Thành phần | Nhiệm vụ |
|---|---|---|
| Máy CT | CTScanner, Gantry, XRayTube, Collimator, DetectorArc | Khung quay, nguồn, chuẩn trực, cung đầu dò |
| Detector | EIDDetector, PCDDetector, Semiconductor, PixelElectrode | Cơ chế chuyển đổi và mặt cắt từng lớp |
| Điện tử | ASIC | Kênh đọc, so sánh ngưỡng, bộ đếm |
| Vật lý | PhotonSystem, ChargeCarrierSystem | Tương tác photon, trôi electron và lỗ trống |
| Đồ thị | PulseGraph, EnergyHistogram | Xung điện, ngưỡng và bin |
| Lâm sàng | ClinicalImageViewer | Giữ ảnh gốc, đánh dấu đúng vùng |

Thanh nguồn là tùy chọn trong ClinicalImageViewer, mặc định tắt. Giữ nguồn trong hồ sơ nội bộ.

**Hình học.** Quy ước hệ thuận tay phải, gốc ở isocenter, trục Z dọc bàn, gantry quay quanh Z trong mặt phẳng XY. Dùng mm cho hình học máy. Khi hiển thị với Three.js, đổi hệ trục tại một nút gốc nếu cần. Dùng pivot thật và hướng tia từ tiêu điểm qua vật đến detector. Ghi hệ số phóng đại cục bộ hoặc nhãn “mô phỏng, không theo tỷ lệ” khi chuyển sang cấp vi mô. Giữ cấu hình máy lai ở S01.1 và phân biệt với máy một nguồn minh họa ở S03.1.

## Chọn hình và kiểm tra khoa học

- **A · Mô phỏng.** Mặc định cho cấu tạo và cơ chế. Dùng paper làm căn cứ, dựng 3D hoặc vector động. Không hiện hình gốc.
- **B · Ảnh gốc.** Dùng cho ảnh CT và kết quả thực nghiệm cần quan sát trực tiếp. Phóng đúng vùng, giữ thang đo, chiều ảnh và dấu hiệu, sau đó chuyển sang giải thích. Không thay ảnh bệnh nhân bằng ảnh mô phỏng.
- **C · Dữ liệu.** Dựng biểu đồ, bảng, công thức hoặc luồng xử lý bằng Canvas/SVG. Giữ đơn vị, trục, mẫu, điều kiện đo. Ghi rõ trên hình khi số liệu là minh họa hoặc đã chuẩn hóa.
- Tra [bản đồ kiến thức](knowledge_base.md) và tài liệu gốc. EID có lớp nhấp nháy và điốt quang. PCD sinh nhiều cặp hạt tải, electron về anode và lỗ trống về cathode. Độ cao xung phụ thuộc năng lượng lắng đọng và thu điện tích. Phân biệt ngưỡng với bin, chia sẻ điện tích với chồng xung. Không mặc định chia đều điện tích hay cộng xung lý tưởng.
- Ghi rõ chuyển động chậm minh họa. Phân biệt kích thước pixel, độ dày lát và độ phân giải. Không quy đổi CTDIvol thành liều bệnh nhân. Giữ riêng kết quả trên phantom, động vật và người. Không dùng hình AI tạo sinh.

## Bàn giao mỗi batch

Theo [quy trình và checklist](production_workflow.md), bàn giao đường dẫn MP4 có phụ đề, SRT, mã cảnh, manifest, cue và kết quả kiểm tra. Nêu rõ điểm chưa kiểm chứng. Chờ duyệt.
