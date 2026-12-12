# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: 2.0 ở VAN_HANH, mã băm mô hình 2d8267ed, ngưỡng quyết định 0.50.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2, NHOM_PT xin chuyển thẳng từ PHAT_TRIEN sang VAN_HANH. Cổng ghi TU_CHOI vì bỏ qua KIEM_DINH, người đăng ký tự duyệt, thiếu EV-CN và EV-GS, đồng thời thiếu ghi chú giải trình.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: Bước 3, CHU_HT chuyển sang KIEM_DINH với EV-DS, EV-CB và EV-MC. Bước 4, UB_AI duyệt VAN_HANH dựa trên EV-KD (kiểm định độc lập), EV-GS (kế hoạch giám sát) và EV-CN (thiết kế giám sát của con người).

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4, ba chỉ số cùng chạm: PSI_DAU_VAO 1.29 (dừng 0.25), TY_LE_KHOP 0.57 (dừng 0.60) và LECH_TY_LE_DUYET 0.32 (dừng 0.12); DI giới tính vẫn 0.99.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): TD-03, Phòng Đào tạo đổi bộ đề sang đề B và không báo chủ mô hình (`bao_cho_chu_mo_hinh = KHONG`). Cùng một điểm số không còn mang ý nghĩa như lúc huấn luyện, nên tỷ lệ đề xuất duyệt lên 0.87. TD-04 ở T5 quy đổi điểm đề B về thang đề A, sau đó PSI điểm bài kiểm tra trở về 0.00.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Ứng viên nữ, nhất là người mới vào nghề (TD-05). Số ứng viên nữ tăng từ 108 ở T4 lên 283, phần nữ có từ 2 năm kinh nghiệm trở xuống từ 0.42 lên 0.77 (nam 0.20); tỷ lệ đề xuất duyệt là 0.47 ở nữ so với 0.56 ở nam, DI từ 0.99 xuống 0.83.

Ngưỡng nhóm áp dụng (kết quả từng tháng ở `ket-qua/canh-bao.md`; người được dừng là CHU_HT hoặc RR_AI):

| Chỉ số | Chiều xấu | Cảnh báo / dừng | Lý do chọn |
|---|---|---|---|
| PSI_DAU_VAO | Cao | 0.10 / 0.25 | Mốc kinh nghiệm thường dùng cho PSI; không phải quy định, cần đối chiếu với kết quả kiểm định ở Phần B. |
| TY_LE_KHOP | Thấp | 0.65 / 0.60 | Thấp hơn mức lúc kiểm định (0.69) khoảng 4 và 9 điểm. |
| DI_GIOI_TINH | Thấp | 0.85 / 0.80 | 0.80 là mốc sàng lọc bốn phần năm và khớp yêu cầu Y1 trong Charter; 0.85 để điều tra trước khi chạm mốc dừng. |
| LECH_TY_LE_DUYET | Cao | 0.08 / 0.12 | Lệch 8 và 12 điểm phần trăm so với tỷ lệ duyệt lúc kiểm định (0.55). |

Giới hạn: các ngưỡng được chốt khi nhóm đã thấy số liệu vận hành, nên việc chúng bắt được T4 và T6 không phải là kiểm chứng độc lập. Hành động ghi trong nhật ký giám sát là hành động theo ngưỡng khi rà soát lại; dữ liệu không cho thấy mô hình đã thực sự bị dừng ở T4 hay T6.

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không trôi thêm; PSI lớn nhất giảm nhẹ từ 0.18 ở T5 xuống 0.17 ở T6 (đều ở đặc trưng số năm kinh nghiệm; PSI điểm bài kiểm tra 0.00 ở cả hai tháng, số lần vi phạm 0.01 ở cả hai tháng, loại xe 0.02 xuống 0.00), nên biến động đầu ra T6 không do trôi dữ liệu đầu vào.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Thay đổi không kiểm soát (THAY_DOI_KHONG_DUYET): cả 800 quyết định T6 đều chạy phiên bản 2.0 đã duyệt và khớp mã băm 2d8267ed, nhưng ngưỡng thực tế bị đổi lên 0.58 thay vì ngưỡng 0.50 được duyệt trong sổ mô hình, trong khi `du-lieu/nhat-ky-thay-doi.csv` không có dòng nào cho phép đổi ngưỡng (đối chứng T5 dùng đúng 0.50 và tái hiện hợp lệ 800/800). Phát lại quyết định mẫu Q04002 (hồ sơ H01860): phiên bản 2.0 hợp lệ, khớp mã băm 2d8267ed, tính lại đúng điểm 0.5534; ngưỡng 0.58 đề xuất TU_CHOI nhưng ngưỡng được duyệt 0.50 đề xuất DUYET (nhân viên quyết định cuối DUYET). Hướng xử lý: TAM_DUNG dùng ngưỡng 0.58 để rà soát hồ sơ bị ảnh hưởng và chỉ KHOI_PHUC vận hành ở ngưỡng 0.50 sau khi UB_AI phê duyệt.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: Có 84/800 hồ sơ bị đổi đề xuất từ DUYET (ở ngưỡng 0.50) sang TU_CHOI (ở ngưỡng 0.58), gồm 36 nữ và 48 nam; trong đó nhân viên vẫn duyệt 44 hồ sơ (14 nữ, 30 nam) và từ chối 40 hồ sơ (22 nữ, 18 nam). Xét theo mẫu số từng giới ở T6 (268 nữ và 532 nam), nhóm nữ chịu ảnh hưởng nặng hơn rõ rệt: 36/268 nữ (13.4%) bị đổi đề xuất so với 48/532 nam (9.0%); nếu tính trên số hồ sơ đáng lẽ được đề xuất duyệt ở ngưỡng 0.50 thì tỷ lệ bị lật là 36/114 (31.6%) ở nữ so với 48/299 (16.1%) ở nam, kéo tỷ lệ đề xuất duyệt nữ từ 0.43 xuống 0.29 (nam từ 0.56 xuống 0.47) và đẩy DI giới tính từ 0.83 ở T5 xuống 0.62 ở T6.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Vì DriverFast 2.0 là hệ thống cấp 3 và đổi ngưỡng tác động mạnh đến tỷ lệ duyệt và công bằng giới (thay đổi lớn), đề xuất phải do CHU_HT (Trưởng phòng Tuyển dụng tài xế) lập, qua KD (Nhóm Kiểm định mô hình) đánh giá độc lập hiệu năng và công bằng (EV-KD, EV-CB), qua RR_AI (Trưởng phòng Rủi ro AI) rà soát rủi ro và trình UB_AI (Ủy ban Quản trị AI) phê duyệt trước khi triển khai (nhóm phát triển hay vận hành kỹ thuật không được tự đổi). Phê duyệt phải được ghi đồng bộ ở hai nơi: nhật ký thay đổi (`du-lieu/nhat-ky-thay-doi.csv`, loại NGUONG, đủ người đề xuất, người duyệt và `bao_cho_chu_mo_hinh = CO`) và sổ đăng ký mô hình (`ket-qua/so-mo-hinh.json`, đăng ký phiên bản cấu hình/mã băm mới, không ghi đè bản 2.0, kèm bằng chứng EV-NK).

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG, vì đề xuất duyệt hay từ chối ảnh hưởng tới cơ hội việc làm của từng ứng viên, nên mỗi hồ sơ phải có người xem và quyết định cuối.
- Ai được đảo một đề xuất của mô hình: VH (nhân viên tuyển dụng) xử lý từng hồ sơ, được đảo đề xuất theo cả hai chiều và ghi căn cứ vào nhật ký quyết định. Hồ sơ khiếu nại do người không tham gia quyết định ban đầu xem lại.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: CHU_HT tạm dừng dùng đề xuất trong 1 giờ kể từ khi chạm ngưỡng dừng hoặc phát hiện cấu hình khác sổ, rồi chuyển sang xét thủ công; RR_AI được yêu cầu tạm dừng và báo UB_AI. NHOM_PT và IT không có quyền này.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: T1 0.29, T4 0.43 (tỷ lệ khớp tương ứng 0.71 và 0.57). Tỷ lệ đảo tăng cho thấy nhân viên ngày càng không đồng tình với đề xuất sau khi đổi đề; nó chưa chứng minh ai đúng, vì quyết định của nhân viên chỉ là nhãn thay thế và họ nhìn thấy đề xuất trước khi quyết định. Ở T6 tỷ lệ đảo 0.34 thấp hơn T5 (0.36), nên chỉ số này không bắt được việc đổi ngưỡng.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Chỉ đề nghị huấn luyện lại khi đã kiểm tra nguồn dữ liệu và cấu hình mà hiệu năng trên nhãn đã xác minh vẫn dưới ngưỡng dừng hai kỳ liên tiếp; bản mới đi lại từ G2. UB_AI quyết định ngừng dùng khi mục đích không còn, dữ liệu không còn được phép dùng, hoặc rủi ro vẫn vượt mức chấp nhận sau khắc phục; lưu phiên bản cuối để giải quyết khiếu nại.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TAM_DUNG
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) CHU_HT tạm dừng dùng đề xuất trong 1 giờ kể từ khi phát hiện sai ngưỡng, chuyển sang xét thủ công và giữ nguyên log. (2) Trong 2 ngày làm việc, CHU_HT giao người xét độc lập rà lại 84 hồ sơ đổi đề xuất ở T6, ưu tiên hồ sơ đã bị từ chối và ghi kết quả từng hồ sơ. (3) Trong 5 ngày làm việc, UB_AI xem kết quả phát lại ở ngưỡng 0.50, kiểm định theo giới và thử nghiệm chặn cấu hình sai trước khi quyết định có mở lại. Đây là thời hạn Role 1 đề xuất.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: THAY_DOI_KHONG_DUYET, giống T6. Lệnh SEC (Release 34-70694, ¶13, ¶15) ghi bản triển khai mã RLP lên máy chủ thứ tám bị sót, cờ cũ được dùng lại nên đoạn mã Power Peg ngừng dùng từ 2003 bật lên, và không có quy trình bắt buộc người thứ hai soát việc triển khai. Ở T6, cấu hình chạy (ngưỡng 0.58) lệch với cấu hình đã duyệt (0.50) mà không có dòng nào trong nhật ký thay đổi; cả hai đều là thay đổi chạy ngoài cổng phê duyệt. Điểm khác: Knight lỗ trong khoảng 45 phút, còn T6 lệch kéo dài cả tháng nên mất nhiều hồ sơ hơn.
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: 97 email (lệnh SEC ¶19, trang 6–7), bắt đầu khoảng 8:01 sáng, trước 9:30 mở cửa. SEC ghi Knight không thiết kế các email này làm cảnh báo hệ thống và nhân viên nhìn chung không đọc, nên không ai coi chúng là lệnh dừng. Ngoài ra Knight không có thủ tục dừng SMARS khi hoạt động bất thường (¶21) và không có quy trình hướng dẫn nhân viên ứng phó sự cố (mục D phần các phát hiện); hệ quả là hơn 460 triệu USD lỗ (¶17) và án phạt 12 triệu USD. Liên hệ DriverFast: ngưỡng nào cũng phải gắn với người nhận cảnh báo, người được dừng và hạn phản ứng (CHU_HT trong 1 giờ), như `nguong.csv`.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): gần 400.000 hồ sơ người nộp đơn ở New York ([báo cáo NYDFS 3/2021](https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf), trang 6); kết luận KHONG_VI_PHAM: không có bằng chứng phân biệt đối xử cố ý hay tác động bất lợi (trang 2 và 6), nữ và nam có đặc điểm tín dụng tương đương nhận kết quả tương tự (trang 5); báo cáo vẫn nêu thiếu sót về chăm sóc khách hàng và minh bạch. Một khiếu nại lan truyền mạnh không phải bằng chứng thống kê: NYDFS phải phân tích hồi quy cả tập hồ sơ mới kết luận được, giống cách DriverFast dùng DI cùng khoảng tin cậy thay vì một ca đơn lẻ.
- SR 11-7: ba thành phần của thẩm định mô hình: (1) đánh giá tính hợp lý về khái niệm (conceptual soundness), (2) giám sát liên tục (ongoing monitoring), (3) phân tích kết quả (outcomes analysis, gồm kiểm tra ngược) ([SR 11-7, phụ lục hướng dẫn](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf), trang 11 và 13). Với mô hình có kỳ dự báo dài, hướng dẫn yêu cầu bổ sung chỉ số cảnh báo sớm trong lúc chờ đủ dữ liệu kiểm tra ngược (trang 15). Thẩm định phải độc lập và có "effective challenge" từ người không xây mô hình.
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: TY_LE_KHOP, vì so đề xuất của mô hình với quyết định của người. Giới hạn: đó chỉ là nhãn thay thế (nhân viên nhìn thấy đề xuất trước khi quyết định) chứ chưa phải kết quả thật như tài xế sau này có lái an toàn không; kết quả thật về sau nhiều tháng và chỉ có cho người được nhận. Vì vậy chỉ số này phát hiện chậm và có thể mù với lỗi mà nhân viên cùng mắc, như T6 khi tỷ lệ khớp 0.66 không báo gì dù ngưỡng đã bị đổi.
