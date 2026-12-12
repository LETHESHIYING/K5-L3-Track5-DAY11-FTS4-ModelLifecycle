# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Tháng t là mẫu ngẫu nhiên n = 800 rút từ cùng phân phối với hồ sơ kiểm định; PSI > 0 chỉ do nhiễu lấy mẫu | Phân phối ít nhất một đặc trưng của tháng t đã khác lúc kiểm định | 0.01 cho PSI lớn nhất trong 4 đặc trưng (so với phân phối bootstrap) | Một phía (chỉ phía PSI lớn; PSI không âm) |
| Đặc trưng × tháng | Phân phối các khoảng của đặc trưng trong tháng giống lúc kiểm định | Phân phối đã khác ở ít nhất một khoảng | 0.05 mỗi ô; với 24 ô dùng thêm Bonferroni (0.05/24) và Benjamini–Hochberg (FDR 0.05) | Một phía theo thống kê χ² (chỉ đuôi lớn; không đặt trước hướng thay đổi của từng khoảng) |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ đề xuất duyệt giữ mức lúc kiểm định, không có điểm đổi | Mức trung bình đã dịch chuyển từ một quyết định nào đó | CUSUM k = 0.5, h = 5, tương ứng khoảng 1/465 báo động sai mỗi quan sát mỗi phía (ARL0 ≈ 465) | Hai phía (cả tăng lẫn giảm) |
| DI giới tính tháng t | DI thật của tháng t ≥ 0.80 (không có tác động bất lợi) | DI thật của tháng t < 0.80 | 0.025 một phía, tương đương KTC bootstrap 95% hai phía: bác bỏ H0 khi cận trên KTC < 0.80; KTC chứa 0.80 nghĩa là chưa đủ bằng chứng chứ không phải đạt | Một phía (chỉ phía DI thấp) |

Đăng ký trước khi chạy `scripts/kiem_dinh.py`; chưa ai trong nhóm xem `ket-qua/phan-b-*.md`.

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6 (p bootstrap 0.0005 ở cả bốn tháng, nhỏ hơn α = 0.01; T1 p = 0.1059 và T2 p = 0.3018 không bác bỏ)
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Lỏng. Dưới H0 PSI lớn nhất chỉ có phân vị 99 là 0.019 và giá trị lớn nhất trong 2000 mẫu là 0.029, nên 0.10 cao gấp hơn 5 lần phân vị 99. Gần như không có báo động sai, nhưng một trôi thật với PSI từ 0.03 đến 0.09 đã vượt phân phối không mà quy tắc 0.10 vẫn bỏ qua. Ngưỡng 0.10 không gắn với tỷ lệ báo động sai nào.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp: 0.017, 0.014, 0.017, 0.012 ở bốn đặc trưng, đúng bằng p99 bootstrap. Bootstrap giữ cố định 977 hồ sơ gốc và chỉ rút lại 800 hồ sơ tháng, nên nhiễu chỉ đến từ mẫu tháng (1/N). Hệ số 1/M + 1/N dành cho trường hợp cả hai tập đều là mẫu và cho ngưỡng lệch gần gấp đôi (0.030 so với 0.017).
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không. Cả hai chạm p = 0.0005 (giá trị nhỏ nhất với 2000 mẫu) nhưng PSI T4 là 1.286, cao hơn T6 (0.173) khoảng 7 lần. p-value chỉ nói khó là nhiễu, không nói độ lớn; phải báo cả PSI. Với T6 còn phải lưu ý nguyên nhân chính không nằm ở đầu vào mà ở ngưỡng bị đổi.

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6/24, 5/24, 5/24
- Ô bị loại sau hiệu chỉnh: T5 · Loại xe (χ² = 7.0, 2 bậc tự do, p = 3.06e-02)
- Vì sao ô đó nhiều khả năng là báo động sai: p = 0.0306 chỉ vượt α = 0.05 chưa hiệu chỉnh, không qua Bonferroni (0.00208) lẫn BH, trong khi năm ô còn lại có p từ 1e-15 đến 1e-93. Với 24 phép kiểm, nếu mọi H0 đúng thì kỳ vọng 24 × 0.05 = 1.2 báo động sai và xác suất có ít nhất một báo sai là 0.71. Ngoài ra nhật ký thay đổi không có dòng nào đụng tới loại xe ở T5 (TD-04 là quy đổi điểm, TD-05 là ứng viên nữ), và loại xe ở các tháng khác đều p > 0.36.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406 (báo động phía tăng tại Q02421)
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107 (báo động phía giảm tại Q04116; ngưỡng bị đổi thực tế từ đầu T6, Q04001, nên ước lượng muộn khoảng 106 quyết định)
- Báo động không nối được với thay đổi nào trong nhật ký: Báo động phía giảm ở T2 (Q01503, điểm bắt đầu Q01494): nhật ký thay đổi không có dòng nào ở T2. Báo động giảm ở T3 (Q01651) chỉ nối được một cách gián tiếp với TD-02 (chiến dịch tuyển người mới).
- Giải thích bằng ARL0: Với k = 0.5, h = 5, trung bình khoảng 465 quan sát mới có một báo động sai mỗi phía. Trên 4.800 quyết định kỳ vọng vài lần báo sai mỗi phía (script đếm tổng cộng 34 lần báo, kể cả báo lặp sau đặt lại), nên một báo động đứng riêng không đủ để kết luận có thay đổi; phải nối được với nhật ký thay đổi hoặc cột ngưỡng mới là bằng chứng. T4 nối với TD-03, T6 nối với ngưỡng 0.58.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 và T6. T4 có KTC [0.91, 1.00] nằm trên 0.80 (không có tác động bất lợi), T6 có KTC [0.50, 0.75] nằm dưới 0.80 (bằng chứng DI thấp). T5 có DI 0.83 với KTC [0.71, 0.96] vẫn chứa 0.80 nên chưa đủ bằng chứng dù điểm DI đã thấp.
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362 (khoảng 4 tháng gộp ở mức khoảng 100 nữ mỗi tháng; là cận dưới vì bỏ qua nhiễu của nhóm nam)
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Báo DI kèm KTC 95% và số nữ, không chỉ điểm DI. Gộp luỹ kế 3 đến 4 tháng (khoảng 360 nữ) làm phép kiểm chính; theo dõi từng tháng chỉ để cảnh báo sớm. Cảnh báo khi cận dưới KTC xuống dưới 0.80, dừng khi cận trên xuống dưới 0.80 (như T6), và coi KTC chứa 0.80 là chưa đủ bằng chứng chứ không phải đạt. Ở T5 (283 nữ) gộp hai tháng sẽ cho kết luận chắc hơn. Cần chạy kèm CUSUM trên tỷ lệ duyệt theo giới để phát hiện nhanh hơn.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1,3,5,6,8,10
- Lý do, mỗi đoạn một câu:
  - [1] Gộp 4.800 quyết định che biến động theo tháng, chẳng hạn PSI điểm bài kiểm tra lên 1.29 ở T4.
  - [3] Với 40 phép kiểm ở mức 0.05, ngay cả khi mọi H0 đều đúng cũng kỳ vọng hai báo động mỗi tháng, nên cần hiệu chỉnh và điều tra trước khi huấn luyện lại.
  - [5] So sánh DI ở hai tháng có cơ cấu ứng viên khác nhau chưa tách được tác động của bản cập nhật khỏi thay đổi thành phần và nhiễu lấy mẫu.
  - [6] Chọn ngưỡng sau khi xem đủ sáu tháng để giữ một báo động làm sai lệch đánh giá trên chính giai đoạn đó.
  - [8] Đầu vào ổn định vẫn có thể đi kèm thay đổi ngưỡng quyết định hoặc quan hệ giữa đầu vào và kết quả, nên cần kiểm tra cấu hình và đối chiếu nhãn.
  - [10] p = 0.03 chưa cho biết độ lớn hay tác hại của thay đổi, đặc biệt khi đã kiểm nhiều đặc trưng.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): TP = 843, FP = 6128, FN = 1709, TN = 29775 (tổng 38455; dương tính thật 2552, cảnh báo 6971)
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: độ nhạy 0.330, PPV 0.121, độ đặc hiệu 0.829; khoảng 8.3 cảnh báo cho mỗi ca thật
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Nhãn được đặt theo thời điểm bác sĩ đã can thiệp, nên các đặc trưng phản ánh hành động của bác sĩ (cấy máu, kháng sinh) cũng dự báo được nhãn. Đó là rò rỉ nhãn: mô hình học phát hiện việc bác sĩ đã nghi ngờ, không phải phát hiện sớm, nên AUC lúc phát triển cao hơn khi dùng thực tế.
- Một lý do AUC theo khung giờ bị lệch: Mỗi bệnh nhân đóng góp số khung giờ rất khác nhau và các khung giờ của cùng một người tương quan nhau; bệnh nhân nằm lâu chi phối AUC và nhiều khung giờ sau khởi phát dễ dự báo làm AUC lạc quan, không phản ánh việc cảnh báo kịp thời cho từng ca.
- Giai đoạn COVID hiện ra ở kiểm định nào: CUSUM trên tỷ lệ cảnh báo (và khoảng tin cậy hiệu hai tỷ lệ), đúng như điểm B3 và B4 của bài này; PSI đầu vào hay hiệu năng không cần nhãn cũng bắt được nếu có theo dõi tỷ lệ cảnh báo hằng tuần.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: tỷ lệ cảnh báo 0.0938 lên 0.2055, hiệu +0.1116, KTC 95% [0.1004, 0.1229], không chứa 0
- Tuần CUSUM báo động: tuần +7 (S = 8.3 > 5; mức nền 0.0899 từ 6 tuần đầu, k = 0.5, h = 5), tức khoảng một tuần sau ca COVID đầu tiên và sớm hơn việc Michigan tạm dừng cảnh báo vào tháng 4/2020
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Lớn hơn. Cùng một người nằm nhiều ngày nên các quan sát tương quan dương, cỡ mẫu hiệu dụng nhỏ hơn số bệnh-nhân-ngày, sai số chuẩn thật lớn hơn và KTC thật rộng hơn con số đã tính. Với hiệu +0.11 thì kết luận vẫn không đổi.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Đây là trôi đầu vào (số bệnh nhân giảm 35%, cơ cấu bệnh nhân đổi), nhưng đồng thời là tín hiệu hành vi của mô hình. Khi chưa có nhãn sepsis chưa thể kết luận mô hình hỏng, chỉ kết luận được là tỷ lệ cảnh báo đã đổi bất thường và cần điều tra, tạm dừng hoặc gắn cờ theo ngưỡng đã thống nhất.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Sàng lọc. §1607.4(D) cũ đã cho phép coi chênh lệch số nhỏ, không có ý nghĩa thống kê, là chưa đủ tác động bất lợi. Ở bài 4, T5 có DI 0.83 nhưng KTC [0.71, 0.96] chứa 0.80 và T1 có DI 0.91 nhưng cận dưới 0.75, nên điểm DI không thay được kiểm định có khoảng tin cậy.
- Rủi ro còn lại nếu bỏ báo cáo DI: Trách nhiệm disparate impact theo Title VII và án lệ vẫn còn, cùng nghĩa vụ công bố impact ratio của NYC Local Law 144 và nghĩa vụ giám sát sau triển khai theo EU AI Act (hệ thống tuyển dụng thuộc Phụ lục III). Bỏ báo cáo là mất bằng chứng tự bảo vệ và không phát hiện được thiên lệch.
- Câu gửi Ủy ban: Dù con số 0.80 không còn nằm trong văn bản liên bang, nhóm vẫn giữ DI làm ngưỡng sàng lọc nội bộ và kết luận dựa trên khoảng tin cậy 95% cùng cỡ mẫu theo từng nhóm, vì trách nhiệm theo Title VII, NYC LL144 và EU AI Act vẫn còn.
