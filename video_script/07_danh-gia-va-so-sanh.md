# 07 · Đánh giá và so sánh

[Mục lục](00_muc-luc.md) · Đợt 3 · 10:55–11:40 · v02 · 109 từ lời bình

## S07.1 · Ba cách thu nhận thông tin

| Phân cảnh & thời lượng | Lời bình chi tiết (Voice-over) | Hình ảnh / Sơ đồ / Bảng biểu | Chú thích & nguồn trích dẫn | Ghi chú trình bày |
|---|---|---|---|---|
| 10:55–11:20<br>25 giây | Nhìn hàng đầu tiên của bảng. CT tích phân thông thường cộng tín hiệu từ một phổ tia X. CT hai mức năng lượng, hay DECT, khai thác hai phổ để phân biệt vật chất. PCCT phân loại xung ngay tại đầu dò. Khi có đủ thông tin phổ, cả DECT và PCCT đều có thể tạo bản đồ iod. | Tự vẽ · V07.1 | **V07.1** Đối chiếu EID một phổ, DECT dùng EID và PCCT.<br>Tự tổng hợp từ PC01 §1.3, CT07 §1.5, Leng và cs., 2019, P02 tr. 4, Table 2, PC04 §1.4 | Chỉ chiếu hai hàng phép đo và bản đồ iod. Tô lần lượt ba cột rồi hai ô có thể tạo bản đồ. Giữ điều kiện đủ thông tin phổ. Lưu hai hàng cuối trong hồ sơ. |

## S07.2 · Điều kiện triển khai

| Phân cảnh & thời lượng | Lời bình chi tiết (Voice-over) | Hình ảnh / Sơ đồ / Bảng biểu | Chú thích & nguồn trích dẫn | Ghi chú trình bày |
|---|---|---|---|---|
| 11:20–11:40<br>20 giây | Ở cùng thông lượng, pixel nhỏ nhận ít photon hơn trong mỗi khoảng đo. Nhờ vậy, chồng xung giảm nhưng nguy cơ chia sẻ điện tích giữa các pixel tăng. Ngoài chi phí máy, cần dự toán máy chủ tái tạo, đường truyền và hệ thống lưu ảnh PACS. | Tự vẽ · V07.2 | **V07.2** Các giới hạn vật lý và yêu cầu triển khai.<br>Tự tổng hợp từ PC03 §1.2–1.4, PC05 §3, PC08 §1.4<br>P08 tr. 4. | Chiếu hai cột điều kiện và hệ quả. Minh họa số sự kiện giảm trên mỗi kênh khi thu nhỏ pixel, sau đó tô chia sẻ ở biên và chồng xung khi nhiều sự kiện đến sát nhau. Hàng hạ tầng nêu máy, máy chủ, đường truyền và PACS. Không báo giá. |

### V07.1 · Khác nhau ở phép đo

Bảng đầy đủ để tra cứu. Trên phim chỉ chiếu hai hàng đầu dưới tiêu đề.

| Tiêu chí | EID một phổ | DECT dùng EID | PCCT |
|---|---|---|---|
| Phép đo | Tích phân tín hiệu | Tích phân theo hai phổ | Đếm xung vượt ngưỡng |
| Bản đồ iod từ dữ liệu phổ | Thiếu thông tin phổ độc lập | Có | Có khi đủ dữ liệu phổ |
| Chi tiết nhỏ | Phụ thuộc hình học và tái tạo | Tùy hệ thu nhận | Có thể đọc riêng subpixel ở UHR |
| Nhiễu điện tử | Có đóng góp | Có đóng góp | Hạn chế bằng ngưỡng thấp |

### V07.2 · Điều kiện cần cân nhắc

| Điều kiện | Hệ quả | Hướng xử lý |
|---|---|---|
| Pixel nhỏ, cùng thông lượng tới | Ít sự kiện mỗi kênh, giảm chồng xung nhưng tăng chia sẻ điện tích | Phối hợp kênh lân cận |
| Nhiều sự kiện sát nhau | Chồng xung, méo phổ | Mạch nhanh và hiệu chỉnh |
| Máy và hạ tầng cho nhiều lát mỏng và chuỗi ảnh phổ | Cần máy chủ tái tạo, đường truyền và PACS | Dự toán máy, máy chủ và PACS |

Cột hướng xử lý chỉ lưu trong hồ sơ. Trên phim gộp tải của từng kênh và chồng xung vào diễn tiến thu nhỏ pixel. Kết bằng chi phí máy và hạ tầng. Không báo giá thiết bị.

---

[Ứng dụng lâm sàng](06_ung-dung-lam-sang.md) · [Triển vọng phát triển](08_trien-vong.md)
