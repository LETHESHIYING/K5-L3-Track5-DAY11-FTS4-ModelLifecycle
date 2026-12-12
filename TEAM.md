# TEAM · Track 5 · Day 11

- **Tên nhóm** FTS4
- **Lớp** K5-L3 · Track 5
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi** Chờ xác nhận

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @LETHESHIYING | | | Cổng, sổ mô hình, báo cáo 1 và 5, B5, Charter và tích hợp. |
| 2 | @kienHD03 | | | Tái hiện, điều tra T6, báo cáo 3 và B3. |
| 3 | @emvuthosan | | | Ngưỡng, sáu tháng giám sát, báo cáo 2 và 4, B1 và B4. |
| 4 | @bngcVu (đề xuất) | | | Đối chiếu ca thật, B0 và B2, tổng hợp Phần B và ma trận. |

Xem [phân công và điều kiện bàn giao](PHAN-CONG.md).

## Vai trong ba chu trình và Lab 11

Lịch dự kiến theo số Role. Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | 1 | 2 | 3 |
| Chu trình 2 · Tái hiện quyết định | 2 | 3 | 4 |
| Chu trình 3 · Ngưỡng | 3 | 4 | 1 |
| Lab 11 | 4 | 1 | 2 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @LETHESHIYING

- Việc đã làm với hỗ trợ của Codex: hoàn thiện năm cổng, tạo sổ 2.0 gồm cả lần chuyển bị từ chối, soạn đề xuất cho Ủy ban và tích hợp Charter.
- Điều học được: Qua lần chuyển bị từ chối ở bước 2, mình hiểu vì sao phải lưu cả lần duyệt thất bại. Nhờ có dòng đó, mình có thể chỉ ra rằng nhóm phát triển đã thử tự đưa phiên bản 2.0 vào vận hành. Hai dòng tiếp theo cho thấy chủ hệ thống đã chuyển mô hình sang kiểm định trước khi Ủy ban Quản trị AI duyệt triển khai.

### @kienHD03

- Việc đã làm: hoàn thiện bảng tái hiện quyết định V1–V8 (`ngay-11/tai-hien.csv`) và kiểm tra đạt bằng `scripts/kiem_tai_hien.py`; chạy phát lại `scripts/tai_hien.py` cho T5, T6 và quyết định mẫu `Q04002` (đối chiếu mã băm `2d8267ed`, điểm `0.5534`, ngưỡng `0.58` so với `0.50`); viết mục 3 báo cáo vòng đời điều tra T6 với đầy đủ mẫu số hai giới (36/268 nữ, 48/532 nam), số hồ sơ nhân viên vẫn duyệt (44/84), thẩm quyền duyệt và nơi ghi nhận thay đổi.
- Điều học được: biểu đồ trôi dữ liệu đầu vào (PSI) không phát hiện được thay đổi cấu hình không kiểm soát như việc nâng ngưỡng 0.50 lên 0.58 ở T6; chỉ có vết kiểm toán đầy đủ (sổ đăng ký có mã băm, nhật ký quyết định đúng lúc chấm và nhật ký thay đổi) mới tái hiện được quyết định cũ, và khi đánh giá tác động theo giới cần tính theo tỷ lệ trên mẫu số từng nhóm thay vì chỉ nhìn số lượng tuyệt đối.

### @emvuthosan

- Việc đã làm với hỗ trợ của Claude Code: bốn cặp ngưỡng, nhật ký giám sát sáu tháng, mục 2 và 4 báo cáo, B0, B1 và B4.
- Bàn giao cho Role 1: bốn cặp ngưỡng trùng đề xuất trong Charter. Điểm nên xem lại là TY_LE_KHOP (dừng 0.60): ở T6 tỷ lệ khớp 0.66 không báo gì dù ngưỡng quyết định đã bị đổi, nên cần thêm kiểm tra cấu hình đang chạy với sổ mô hình.
- Điều học được: một chỉ số nằm trong ngưỡng chưa chắc mô hình đang chạy đúng. Ở T6, TY_LE_KHOP 0.66 vẫn ở mức bình thường, trong khi DI_GIOI_TINH 0.62 và LECH_TY_LE_DUYET 0.14 đã chạm mức dừng, nên phải đọc các chỉ số cùng nhau. Các chỉ số này cũng chỉ cho thấy hậu quả; muốn biết ngưỡng quyết định đã bị đổi từ 0.50 lên 0.58 thì phải đối chiếu cấu hình đang chạy với sổ mô hình.

### @bngcVu

- Việc đã làm với hỗ trợ của Claude Code: đăng ký trước giả thuyết B0 (H0, H1, α, chiều kiểm định cho bốn câu) và commit riêng trước khi chạy `scripts/kiem_dinh.py`; chạy `da-kiem` và điền B2 (6/24 báo động chưa hiệu chỉnh, 5/24 sau Bonferroni và BH, ô bị loại là T5 · Loại xe); viết mục 6 báo cáo đối chiếu Knight Capital (97 email trước giờ mở cửa theo lệnh SEC ¶19), Apple Card/NYDFS và SR 11-7; điền ma trận tám kiểm soát G1–G5, GS, TD, NG và kiểm bằng `scripts/kiem_ma_tran.py`. Hai con số Apple Card và SR 11-7 chưa đối chiếu được với văn bản gốc và còn ghi "CẦN ĐỐI CHIẾU".
- Điều học được: một báo động chưa hiệu chỉnh không đủ để kết luận, vì với 24 phép kiểm ở α = 0.05 ta kỳ vọng 1.2 báo động sai; và cần đăng ký giả thuyết trước khi nhìn số để không rơi vào HARKing. Mỗi kiểm soát trong ma trận phải gắn với một chức danh có thẩm quyền và một bằng chứng gọi được tên, chứ không phải bên kỹ thuật vận hành. Số liệu từ báo chí không thay được văn bản gốc khi trích dẫn.
