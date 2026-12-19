# Công cụ dựng PCCT · Kiểm kê 19/12/2026

[Quy trình sản xuất](production_workflow.md) · [Bàn giao](../context.md)

| Thành phần | Kết quả kiểm kê | Giới hạn đã biết |
|---|---|---|
| Node.js | 24.11.1 | Dùng cho mã JavaScript |
| Python hệ thống | 3.11.9 | Tách khỏi môi trường TTS |
| [explainer-video](../explainer-video/package.json) | 4.0.0, [repo gốc](https://github.com/doorlessai/explainer-video) | Có dependencies cục bộ. Đọc [hướng dẫn riêng](../explainer-video/AGENTS.md) khi làm trong repo |
| Three.js | 0.170.0 ở cả hai bộ dựng | Mô hình 3D và camera |
| Canvas 2D, WebGL 2 | Có mã dựng và Chrome | Chưa đo hiệu năng hay xác nhận WebGL 2 dùng GPU trong phiên dựng mới |
| Playwright Core | 1.65.2 trong explainer-video, 1.51.1 trong bộ cũ | Không dựa vào node_modules của vùng bảo vệ để ghi hoặc cài đặt |
| FFmpeg, FFprobe | 9.1 Full Build qua WinGet | Đã kiểm tra phiên bản. PATH trong sandbox chưa nhận lệnh trực tiếp |
| NVIDIA | GeForce RTX 3050 Ti Laptop GPU, driver 610.91 | FFmpeg liệt kê h264_nvenc. Chưa thử mã hóa |
| VieNeu-TTS | Mã cũ dùng v3 Turbo, ONNX FP32 offline | Có thư viện trong môi trường ThreadStudio. Chưa thử tổng hợp v1 |

## Giọng tham chiếu

[06 - Ngọc Huyền.wav](../presentation_for_codex/tts/06%20-%20Ngọc%20Huyền.wav) là WAV PCM mono 16 bit, 48.000 Hz, 599.040 mẫu, 12,48 giây. Đây là mẫu giọng. Lời bình 33 cảnh cần được thu hoặc tổng hợp riêng. Giữ nguyên tệp này.

- Python TTS nằm ở `D:\threadstudio-main\.venv\Scripts\python.exe`.
- Chrome nằm ở `C:\Program Files\Google\Chrome\Application\chrome.exe`.
- Chỉ đọc [mã tham khảo TTS](../presentation_for_codex/video/shared/audio/tts_v11_full1000.py) và [ghép giọng](../presentation_for_codex/video/shared/audio/assemble_voice.py). Các script cũ có đích ghi riêng. Không chạy trực tiếp cho dự án mới.

## Kiểm tra môi trường từ PowerShell

Các lệnh sau chỉ đọc thông tin. Phiên bản thư mục WinGet có thể thay đổi sau cập nhật. Nếu không có quyền đọc, kiểm tra quyền của phiên làm việc.

```powershell
node --version
python --version
nvidia-smi --query-gpu=name,driver_version --format=csv
$bin = Join-Path $env:LOCALAPPDATA 'Microsoft\WinGet\Packages\Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe\ffmpeg-9.1-full_build\bin'
& (Join-Path $bin 'ffmpeg.exe') -version
& (Join-Path $bin 'ffprobe.exe') -version
& (Join-Path $bin 'ffmpeg.exe') -hide_banner -encoders | Select-String 'h264_nvenc'
```

## Chọn cách thể hiện

Áp dụng [Master Prompt v2.0](master_prompt.md) và [token Clinical Studio Light](../video/engine/design/tokens.json). Lấy machine-cutaway-3d làm nền. Các style còn lại chỉ tham khảo kỹ thuật, không thay bảng màu hoặc bố cục chung.

Trong [styles](../explainer-video/styles/), ưu tiên tham khảo `machine-cutaway-3d` cho gantry, `exploded-3d` cho cụm detector và `branch-hardware-3d` cho mạch đọc. Dùng Canvas cho đồ thị và chú thích. Dùng ảnh nghiên cứu gốc cho dấu hiệu lâm sàng. Ghi “mô phỏng” và mức độ đúng tỷ lệ trên mô hình khi cần.

## Phối hợp hình ảnh theo 8 phần

Ba phương thức gồm mô hình 3D bằng Three.js, đồ họa 2D bằng Canvas và hình gốc từ nghiên cứu. Chọn theo điều cần giải thích trong từng cảnh. Các mẫu dưới đây là gợi ý, có thể kết hợp hoặc bỏ qua khi ảnh gốc đã thể hiện rõ nội dung.

| Phần | Phương thức | Cách triển khai | Mẫu tham khảo khi cần 3D |
|---|---|---|---|
| 01 · Giới thiệu | Three.js + Canvas + hình gốc | Định vị hai dãy đầu dò trên V01.1 và hiện dòng thời gian V01.2 | machine-cutaway-3d |
| 02 · Nguyên lý | Three.js + Canvas + hình gốc | Theo photon và hạt tải, đồng bộ xung với ngưỡng và đối chiếu V02.1–7 | lesics-engineering-3d |
| 03 · Cấu tạo | Three.js + Canvas + sơ đồ gốc | Mở gantry, tách lớp detector, theo tín hiệu đến ASIC và bộ đếm | machine-cutaway-3d, exploded-3d, branch-hardware-3d |
| 04 · Tạo ảnh | Canvas + Three.js + hình gốc | Mô phỏng quét xoắn ốc, tô từng nhánh V04.4 và đối chiếu V04.3 | machine-cutaway-3d |
| 05 · Hiệu năng | Canvas + dữ liệu và hình gốc | Đối chiếu mẫu thử, biểu đồ CNR và CTDIvol, giữ điều kiện đo | — |
| 06 · Lâm sàng | Hình gốc + Canvas | Chỉ mũi tên trên ảnh stent, phổi, tai và gan. Tách bảng đoàn hệ khỏi ảnh ca bệnh | — |
| 07 · So sánh | Canvas | Tô từng hàng của V07.1 và V07.2 theo lời bình | — |
| 08 · Triển vọng | Three.js + hình gốc + Canvas | Minh họa bờ K, đối chiếu bản đồ iod và gadolinium trên tim chó, kết bằng V08.2 | lesics-engineering-3d |

Skill `$explainer-video` đã trỏ đến [repo cục bộ](../explainer-video/). Tra [danh mục style](../explainer-video/styles/INDEX.md) khi chọn mẫu. Dữ liệu và caption trong [sổ nguồn](source_registry.md) quyết định nội dung khoa học của từng cảnh.
