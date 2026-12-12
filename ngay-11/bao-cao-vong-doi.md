# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: 2.0 ở VAN_HANH, mã băm mô hình 2d8267ed, ngưỡng quyết định 0.50.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2, NHOM_PT xin chuyển thẳng từ PHAT_TRIEN sang VAN_HANH. Cổng ghi TU_CHOI vì bỏ qua KIEM_DINH, người đăng ký tự duyệt, thiếu EV-CN và EV-GS, đồng thời thiếu ghi chú giải trình.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: Bước 3, CHU_HT chuyển sang KIEM_DINH với EV-DS, EV-CB và EV-MC. Bước 4, UB_AI duyệt VAN_HANH dựa trên EV-KD (kiểm định độc lập), EV-GS (kế hoạch giám sát) và EV-CN (thiết kế giám sát của con người).

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: …
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): …
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: …

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không trôi thêm; PSI lớn nhất giảm nhẹ từ 0.18 ở T5 xuống 0.17 ở T6 (đều ở đặc trưng số năm kinh nghiệm; PSI điểm bài kiểm tra 0.00 ở cả hai tháng, số lần vi phạm 0.01 ở cả hai tháng, loại xe 0.02 xuống 0.00), nên biến động đầu ra T6 không do trôi dữ liệu đầu vào.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Thay đổi không kiểm soát (THAY_DOI_KHONG_DUYET): cả 800 quyết định T6 đều chạy phiên bản 2.0 đã duyệt và khớp mã băm 2d8267ed, nhưng ngưỡng thực tế bị đổi lên 0.58 thay vì ngưỡng 0.50 được duyệt trong sổ mô hình, trong khi `du-lieu/nhat-ky-thay-doi.csv` không có dòng nào cho phép đổi ngưỡng (đối chứng T5 dùng đúng 0.50 và tái hiện hợp lệ 800/800). Phát lại quyết định mẫu Q04002 (hồ sơ H01860): phiên bản 2.0 hợp lệ, khớp mã băm 2d8267ed, tính lại đúng điểm 0.5534; ngưỡng 0.58 đề xuất TU_CHOI nhưng ngưỡng được duyệt 0.50 đề xuất DUYET (nhân viên quyết định cuối DUYET). Hướng xử lý: TAM_DUNG dùng ngưỡng 0.58 để rà soát hồ sơ bị ảnh hưởng và chỉ KHOI_PHUC vận hành ở ngưỡng 0.50 sau khi UB_AI phê duyệt.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: Có 84/800 hồ sơ bị đổi đề xuất từ DUYET (ở ngưỡng 0.50) sang TU_CHOI (ở ngưỡng 0.58), gồm 36 nữ và 48 nam; trong đó nhân viên vẫn duyệt 44 hồ sơ (14 nữ, 30 nam) và từ chối 40 hồ sơ (22 nữ, 18 nam). Xét theo mẫu số từng giới ở T6 (268 nữ và 532 nam), nhóm nữ chịu ảnh hưởng nặng hơn rõ rệt: 36/268 nữ (13.4%) bị đổi đề xuất so với 48/532 nam (9.0%); nếu tính trên số hồ sơ đáng lẽ được đề xuất duyệt ở ngưỡng 0.50 thì tỷ lệ bị lật là 36/114 (31.6%) ở nữ so với 48/299 (16.1%) ở nam, kéo tỷ lệ đề xuất duyệt nữ từ 0.43 xuống 0.29 (nam từ 0.56 xuống 0.47) và đẩy DI giới tính từ 0.83 ở T5 xuống 0.62 ở T6.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Vì DriverFast 2.0 là hệ thống cấp 3 và đổi ngưỡng tác động mạnh đến tỷ lệ duyệt và công bằng giới (thay đổi lớn), đề xuất phải do CHU_HT (Trưởng phòng Tuyển dụng tài xế) lập, qua KD (Nhóm Kiểm định mô hình) đánh giá độc lập hiệu năng và công bằng (EV-KD, EV-CB), qua RR_AI (Trưởng phòng Rủi ro AI) rà soát rủi ro và trình UB_AI (Ủy ban Quản trị AI) phê duyệt trước khi triển khai (nhóm phát triển hay vận hành kỹ thuật không được tự đổi). Phê duyệt phải được ghi đồng bộ ở hai nơi: nhật ký thay đổi (`du-lieu/nhat-ky-thay-doi.csv`, loại NGUONG, đủ người đề xuất, người duyệt và `bao_cho_chu_mo_hinh = CO`) và sổ đăng ký mô hình (`ket-qua/so-mo-hinh.json`, đăng ký phiên bản cấu hình/mã băm mới, không ghi đè bản 2.0, kèm bằng chứng EV-NK).

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: …
- Ai được đảo một đề xuất của mô hình: …
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: …
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: …
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: …

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TAM_DUNG
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) CHU_HT tạm dừng dùng đề xuất trong 1 giờ kể từ khi phát hiện sai ngưỡng, chuyển sang xét thủ công và giữ nguyên log. (2) Trong 2 ngày làm việc, CHU_HT giao người xét độc lập rà lại 84 hồ sơ đổi đề xuất ở T6, ưu tiên hồ sơ đã bị từ chối và ghi kết quả từng hồ sơ. (3) Trong 5 ngày làm việc, UB_AI xem kết quả phát lại ở ngưỡng 0.50, kiểm định theo giới và thử nghiệm chặn cấu hình sai trước khi quyết định có mở lại. Đây là thời hạn Role 1 đề xuất.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: …
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: …
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): …
- SR 11-7: ba thành phần của thẩm định mô hình: …
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: …
