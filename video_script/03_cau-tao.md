# 03 · Cấu tạo và hệ thống kỹ thuật

[Mục lục](00_muc-luc.md) · Đợt 2 · 03:55–06:40 · v02.1 (chờ duyệt) · 401 từ lời bình

## S03.1 · Đường đi của chùm tia

| Phân cảnh & thời lượng | Lời bình chi tiết (Voice-over) | Hình ảnh / Sơ đồ / Bảng biểu | Chú thích & nguồn trích dẫn | Ghi chú trình bày |
|---|---|---|---|---|
| 03:55–04:20<br>25 giây | Trên khung quay gantry, tiêu điểm của bóng phát tia X càng nhỏ, ảnh càng ít nhòe. Bộ lọc tạo dạng hình nơ điều chỉnh phổ và cường độ chùm tia, giúp giảm liều ở ngoại vi cơ thể. Bộ chuẩn trực giới hạn vùng chiếu. Phía đối diện, đầu dò thu tia xuyên qua cơ thể từ nhiều góc. | Tự vẽ · V03.5 | **V03.5** Các bộ phận chính trên hệ CT một nguồn minh họa.<br>Tự tổng hợp từ CT03 §1.2–1.5, CT04 §1.4, PC05 · Document/13- CT instrumentation.pdf, tr. 3, 49. CT instrumentation tr. 22, 34, P01 tr. 5. | Giữ mô hình một nguồn. Nhấn tiêu điểm rồi bộ lọc hình nơ sát bóng phát. Tô hai rìa dày hơn để minh họa cách giảm cường độ tia ngoại vi và thu hẹp dải động tín hiệu ở đầu dò. Theo tia qua chuẩn trực, cơ thể đến PCD. Đổi góc quay và trở lại mô hình ở S03.6. |

## S03.2 · Vì sao có đầu dò đặt theo cạnh?

| Phân cảnh & thời lượng | Lời bình chi tiết (Voice-over) | Hình ảnh / Sơ đồ / Bảng biểu | Chú thích & nguồn trích dẫn | Ghi chú trình bày |
|---|---|---|---|---|
| 04:20–04:53<br>33 giây | Ở hình A, CdTe và CZT hấp thụ mạnh nên tia X chỉ cần đi qua một lớp mỏng. Silicon hấp thụ kém hơn. Ở hình B, tia đi dọc cạnh tấm silicon để tăng quãng đường. Chia tấm thành nhiều đoạn theo chiều sâu giúp phân tải cho các kênh đọc. Tia huỳnh quang ở CdTe hay CZT hoặc photon tán xạ Compton ở silicon có thể sang ô bên cạnh, gây đếm lặp và làm sai năng lượng đo. | Mô hình 3D · V03.1 và V03.6 | **V03.1** Hình học chiếu trực diện và chiếu cạnh. Danielsson và cs., 2021 · [P05](00_muc-luc.md#p05), tr. 10, Fig. 6a–b<br>V03.6 theo PC02 §1.2–1.3, P05 tr. 10 Table 1, P08 tr. 3. P01 tr. 2–3. | Tô mặt rộng A và cạnh B. Ghi “CdTe · cadimi telua” và “CZT · cadimi kẽm telua”. Hiện “Chiều sâu bán dẫn theo tia · 1,6–30 mm tùy vật liệu” cho các thiết kế trong P01. Không so tỷ lệ hai mô hình. Theo từng đoạn đọc ở B rồi nhấn hàng tương tác V03.6 và ô lân cận. |

## S03.3 · Điện cực xác định pixel

| Phân cảnh & thời lượng | Lời bình chi tiết (Voice-over) | Hình ảnh / Sơ đồ / Bảng biểu | Chú thích & nguồn trích dẫn | Ghi chú trình bày |
|---|---|---|---|---|
| 04:53–05:18<br>25 giây | Ở EID, vách phản xạ ánh sáng chiếm một phần diện tích thu hữu ích. Ở PCD, một mặt là cathode chung. Mặt kia có các anode riêng xác định từng pixel. Ta có thể thu nhỏ ô mà không cần vách quang học. Nhìn từ trên xuống, các vạch đậm là lưới chắn tia tán xạ từ cơ thể. | Mô hình 3D · V03.2 → V03.3 | **V03.2** Cathode chung, anode phân đoạn và ASIC. Flohr & Schmidt, 2023 · [P07](00_muc-luc.md#p07), tr. 2, Fig. 1<br>**V03.3** Lưới chống tán xạ và các phần tử thu. Flohr & Schmidt, 2023 · [P07](00_muc-luc.md#p07), tr. 3, Fig. 4<br>PC02 §1.1. P01 tr. 5–7, Table 1–2. | Theo electron về một anode trên mạch đọc. Ghi “Cathode chung (−)” và “Anode phân đoạn (+)”. Hiện “Cạnh ô PCD · 0,11–0,5 mm” cho các thiết kế trong P01. Xoay nhìn từ trên, giữ nét liền mảnh ở biên ô, nét đậm ở lưới và nhóm sắc xám theo Fig. 4. |

## S03.4 · Bên trong một kênh ASIC

| Phân cảnh & thời lượng | Lời bình chi tiết (Voice-over) | Hình ảnh / Sơ đồ / Bảng biểu | Chú thích & nguồn trích dẫn | Ghi chú trình bày |
|---|---|---|---|---|
| 05:18–06:03<br>45 giây | Mỗi anode nối với một kênh của mạch tích hợp chuyên dụng ASIC. Mỗi milimét vuông có thể nhận tới vài trăm triệu photon mỗi giây. Bộ tiền khuếch đại nhạy điện tích đổi điện tích thành tín hiệu điện áp. Bộ định dạng tạo xung ngắn để hạn chế chồng xung. Xung quá ngắn lại làm tăng nhiễu biên độ. Mạch chuyển đổi số sang tương tự, gọi là DAC, đặt điện áp ngưỡng. Các bộ so sánh đối chiếu cùng một xung với từng ngưỡng. Xung này vượt hai ngưỡng nên hai bộ đếm tương ứng cùng tăng một đơn vị. Cuối khoảng đo, mạch xuất số đếm. | Mô hình và sơ đồ · V03.7 → V03.4 | **V03.4** Bộ so sánh độ cao xung và bộ đếm số trong mỗi kênh. Danielsson và cs., 2021 · [P05](00_muc-luc.md#p05), tr. 13, Fig. 7<br>V03.7 theo PC03 §1.1, P05 §3.3.1, P08 tr. 4. P01 tr. 3–4. | Theo V03.7 từ anode qua CSA và bộ định dạng. Khi nói về chồng xung, chú thích “Ô nhỏ hơn · ít photon mỗi kênh, dễ chia sẻ điện tích ở biên” ở cùng thông lượng. Chuyển sang Fig. 7 khi đọc DAC. Tô riêng đường tham chiếu. Đỉnh 80 keV vượt 25 và 65 keV, chỉ hai bộ đếm tăng một. |

## S03.5 · Nguồn điện và tản nhiệt

| Phân cảnh & thời lượng | Lời bình chi tiết (Voice-over) | Hình ảnh / Sơ đồ / Bảng biểu | Chú thích & nguồn trích dẫn | Ghi chú trình bày |
|---|---|---|---|---|
| 06:03–06:25<br>22 giây | Hãy theo ba đường cấp điện. Nguồn cao áp gia tốc electron trong bóng phát. Điện áp phân cực lớn giúp đầu dò thu nhanh hạt tải. Nguồn thứ ba nuôi mạch ASIC. Bóng và mạch sinh nhiệt. Tản nhiệt giúp bảo vệ bóng phát và giữ đáp ứng của mạch đọc ổn định. | Tự vẽ · V03.8a | **V03.8a** Nguồn bóng, phân cực đầu dò và tải nhiệt.<br>Tự tổng hợp từ CT03 §1.3–1.4, PC02 §1.1, PC03 §1.4<br>PC03 §3.2 về tải nhiệt ASIC. P01 tr. 2. | Tô lần lượt ba đường theo chức năng, tách cao áp bóng phát, phân cực bán dẫn và nguồn ASIC. Theo nét đứt thoát nhiệt ở bóng và mạch. Không gán cách làm mát riêng cho hãng. |

## S03.6 · Đưa số đếm ra khỏi khung quay

| Phân cảnh & thời lượng | Lời bình chi tiết (Voice-over) | Hình ảnh / Sơ đồ / Bảng biểu | Chú thích & nguồn trích dẫn | Ghi chú trình bày |
|---|---|---|---|---|
| 06:25–06:40<br>15 giây | Hệ thu nhận DAS gom số đếm từ từng kênh ASIC. Dữ liệu rời khung quay qua đường truyền tốc độ cao. Máy tái tạo xử lý song song rồi lưu ảnh hoàn chỉnh trên PACS. | Tự vẽ · V03.8b | **V03.8b** Đường truyền dữ liệu từ gantry đến hệ thống lưu trữ ảnh.<br>Tự tổng hợp từ CT04 §1.4–1.5, PC05 §1.2, PC08 §1.4. CT instrumentation tr. 7, 48. | Theo ASIC → DAS → máy tái tạo → PACS. Nhấn đường truyền khi dữ liệu rời khung quay. Minh họa xử lý song song bằng bộ xử lý mảng trong bài giảng. Ghi “Số đếm thô” trước tái tạo và “Ảnh” ở PACS. |

### V03.6 · Vật liệu và hướng chiếu trong hai thiết kế điển hình

| So sánh | CdTe hoặc CZT | Silicon |
|---|---|---|
| Đường tia | Qua mặt rộng, quãng đường ngắn | Theo cạnh, quãng đường dài |
| Tương tác cần lưu ý | Huỳnh quang K | Tán xạ Compton |

Tự tổng hợp theo PC02 §1.2–1.3 và Danielsson và cs., 2021, P05 tr. 10, Table 1 và Fig. 6. Hiện cùng S03.2, nhấn đường tia trước, sau đó mới nhấn tương tác có thể làm mất một phần năng lượng khỏi ô thu. Ở CdTe/CZT, tia X huỳnh quang K có thể bị hấp thụ ở ô kế bên. Ở silicon, photon tán xạ Compton chỉ để lại một phần năng lượng trong ô đầu tiên. Nếu cả hai ô đều ghi xung đạt ngưỡng, một photon có thể được đếm hai lần.

**Hồ sơ kỹ thuật S03.3, không chiếu.** P01 tr. 6, Table 1 giả định vách phản xạ dày 0,2 mm cho ô EID 1,1 × 1,1 mm. Khi thu nhỏ ô mà giữ bề dày vách, tỷ lệ diện tích nhạy và hiệu suất liều giảm. Với các kích thước ô PCD nêu ở tr. 5, giới hạn phân giải lý thuyết tại tâm quay khoảng 0,07–0,28 mm khi tiêu điểm rất nhỏ. Tiêu điểm thực tế có thể làm ảnh nhòe hơn.

### V03.7 · Từ điện tích đến số đếm

`Anode → CSA → Bộ định dạng → Các bộ so sánh song song → Bộ đếm từng ngưỡng → Đọc số`

`Mã đặt ngưỡng → DAC → Đầu vào tham chiếu từng bộ so sánh`

Tự vẽ cho S03.4 theo PC03 §1.1 và Danielsson và cs., 2021, P05 tr. 13, §3.3 và Fig. 7. Phần so sánh, DAC và đếm theo Fig. 7. Minh họa riêng ba ngưỡng 25, 65, 90 keV với một đỉnh 80 keV. Không ghép bộ đếm này với ví dụ hai ngưỡng S02.4.

---

[Nguyên lý hoạt động](02_nguyen-ly.md) · [Quy trình tạo ảnh](04_quy-trinh-tao-anh.md)
