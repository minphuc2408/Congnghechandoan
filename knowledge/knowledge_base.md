# PCCT · Bản đồ kiến thức theo kịch bản

**Câu hỏi xuyên suốt** — Đầu dò giữ lại thông tin gì từ mỗi photon, và thông tin ấy thay đổi cách đọc ảnh ra sao?

CT là số tệp trong [ct_notes](../ct_notes/00_README.md), PC là số tệp trong [pcct_notes](../pcct_notes/00_README.md). P và V tra theo [sổ nguồn](source_registry.md).

| Phần | Cơ sở giải thích | Ghi chú | Bằng chứng |
|---|---|---|---|
| 01 · Giới thiệu | Hệ nghiên cứu lai cho phép đối chiếu EID và PCD. Phân biệt giai đoạn nguyên mẫu với thời điểm được phép lưu hành. | CT01, PC01, PC05 | P02 Fig. 3a, P08 và hồ sơ FDA |
| 02 · Nguyên lý | EID tích phân tín hiệu qua scintillator và điốt quang. PCD tạo điện tích trực tiếp trong bán dẫn rồi phân ngưỡng xung. | CT02, CT04, PC01–04 | P01 Fig. 1–3, 7, 9–10 và P02 Fig. 2 |
| 03 · Cấu tạo | Đường tia qua vật liệu, điện trường và kích thước pixel ảnh hưởng hiệu suất hấp thụ và tín hiệu. ASIC khuếch đại, định dạng, so sánh, đếm. | CT03–04, PC02–03, PC05 | P05 Table 1, Fig. 6–7 và P07 Fig. 1, 4 |
| 04 · Tạo ảnh | Hiệu chỉnh đáp ứng, tái tạo từng bin rồi tách vật chất hoặc tách trên dữ liệu chiếu trước khi tái tạo. | CT05–06, CT09, PC03–04 | P01 Fig. 4–5, 10, 19 |
| 05 · Hiệu năng | Tách phép đo trên mẫu thử, chỉ số máy và kết quả trên người. So sánh CNR trong cùng điều kiện. | CT08–09, PC01, PC03, PC05–06 | P01 Fig. 6, 14 và P07 Fig. 5, 9 |
| 06 · Lâm sàng | Đối chiếu thanh stent, giãn tiểu phế quản, bộ phận giả xương bàn đạp và ngấm iod ở gan. | CT07, PC06–07 | P02 Fig. 9, P07 Fig. 6–7, 10–11 |
| 07 · So sánh | DECT mô tả phép đo hai phổ. PCD mô tả công nghệ đầu dò. Khả năng tách vật chất phụ thuộc dữ liệu thu được. | CT07–09, PC01, PC03, PC05, PC08 | P02 Table 2, V07.1–2 |
| 08 · Triển vọng | Học sâu cần kiểm tra khả năng giữ chi tiết. Thí nghiệm iod và gadolinium trên tim chó là bằng chứng tiền lâm sàng. | PC03–04, PC08 | P01 Fig. 12 |

## Những điểm dễ diễn giải sai

- **Năng lượng.** Số cặp hạt tải trung bình xấp xỉ năng lượng lắng đọng chia cho năng lượng tạo một cặp. Thoát huỳnh quang hoặc chia sẻ điện tích có thể làm độ cao xung lệch khỏi năng lượng photon tới.
- **Ngưỡng.** Với bộ đếm tích lũy, số đếm trong dải bằng hiệu hai số đếm vượt ngưỡng liên tiếp. Ví dụ 100 − 30 = 70 ở S02.4 chỉ minh họa. Ngưỡng thấp giảm đóng góp nhiễu điện tử, vẫn còn nhiễu lượng tử.
- **Phổ.** VMI tổng hợp suy giảm ở một năng lượng giả định. Phân biệt keV của VMI với kVp của bóng và với ngưỡng phân loại sự kiện. Tách nhiều vật liệu cần đủ thông tin phổ độc lập hoặc giả thiết bổ sung.
- **Độ phân giải.** 40 lp/cm tương ứng 0,125 mm mỗi vạch rộng bằng nửa chu kỳ. Đây là kết quả mẫu thử Br98. Subpixel, chuẩn trực và khả năng phát hiện tổn thương là các đại lượng khác nhau.
- **Thời gian.** 0,25 s/vòng mô tả gantry. 66 ms áp dụng cho chụp tim hai nguồn có ECG. Thông lượng photon tới cũng khác tốc độ đếm thực.
- **Liều và chẩn đoán.** CTDIvol là chỉ số đầu ra của giao thức. Không dùng để suy trực tiếp liều cá nhân. Không chuyển độ chính xác thành độ nhạy hoặc độ đặc hiệu. Không suy diễn mức giảm liều chung từ một nghiên cứu.

## Tài liệu gốc

Tra [bốn tài liệu CT](../Document/), [mười PDF PCCT](../paper/) và [ma trận bài báo](../pcct_notes/00_paper_matrix.md). Khi nguồn khác nhau về số ngưỡng, chế độ UHR hoặc thông số thiết bị, ghi đúng hệ máy, phiên bản và chế độ của phép đo.
