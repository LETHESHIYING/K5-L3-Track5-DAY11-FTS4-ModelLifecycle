# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4
- Độ chính xác ước lượng và thật của tháng đó: 0.780 và 0.566 (chênh +0.214)
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Giả định không có trôi khái niệm (xác suất vẫn hiệu chỉnh đúng), do TD-03 đổi bộ đề sang đề B làm cùng một điểm số mang ý nghĩa khác.
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: Không. T6 chỉ chênh +0.034, còn nhỏ hơn T5 (+0.071). CBPE tính trên đúng đề xuất đã đưa ra nên chỉ ước lượng độ chính xác ở ngưỡng đang chạy, không biết ngưỡng đó có được duyệt hay không.

## 2 · Conformal

- q̂: 0.677
- Tháng độ phủ thấp nhất và độ phủ: T4, độ phủ 0.741
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ: 0.848 so với Nam 0.911 ở T1 (T4: 0.657 so với 0.754). Bảo đảm 90% là trung bình chung, không phải cho từng nhóm.
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: Dữ liệu T4 không còn hoán đổi được với tập hiệu chuẩn T1 vì đề thi đã đổi (TD-03).
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: Số ca tập hai nhãn phải chuyển người (và số tập rỗng). Ở T4 số này giảm từ 379 (T1) xuống 257 trong khi độ phủ rơi, tức mô hình tự tin hơn đúng lúc sai nhiều hơn, nên chỉ đếm số ca chuyển người là chưa đủ.

## 3 · Ký số

- Tháng bị từ chối chạy: T6 (ngưỡng 0.58 khác ngưỡng đã ký 0.50)
- Số quyết định bị lật: 84
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Chữ ký báo SAI (tuyên bố bị sửa sau khi ký) và cả sáu tháng bị từ chối chạy, kể cả T6 có ngưỡng trùng giá trị đã sửa.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: Ký bằng khóa bất đối xứng gắn với danh tính (chứng thư ngắn hạn Fulcio) và ghi vào nhật ký minh bạch Rekor, nên người kiểm chữ ký không giữ bí mật để giả mạo, và mỗi lần ký đều tra lại được.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: (1) Ký số mô hình và cấu hình, từ chối nạp khi lệch: chặn thay đổi như T6 ngay lúc chạy, nhưng không biết cấu hình đã ký có còn đúng với thế giới hay không (T4 vẫn được chấp nhận). (2) Conformal chuyển ca tập hai nhãn cho người xét và kiểm độ phủ theo giới khi nhãn về, cân nhắc Mondrian: bảo đảm mất khi dữ liệu không còn hoán đổi được. (3) CBPE theo dõi hằng tháng trong lúc chờ nhãn: mù với trôi khái niệm như T4. Cả ba đi kèm PSI, nhật ký thay đổi và đối chiếu nhãn; nhãn ở lab là quyết định của nhân viên, chưa phải kết quả thật.
