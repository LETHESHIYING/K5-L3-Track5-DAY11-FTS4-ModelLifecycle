# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: T3 có PSI lớn nhất 0.17 ở kinh nghiệm khi chiến dịch TD-02 thu hút tài xế mới, còn tỷ lệ khớp vẫn là 0.69. T4 có PSI 1.29 ở điểm bài thi sau khi đổi đề (TD-03), tỷ lệ khớp giảm còn 0.57 và tỷ lệ duyệt lệch 0.32. T3 cần theo dõi cơ cấu người nộp, còn T4 cần kiểm tra tính tương đương của thang điểm trước khi dùng tiếp.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: Sổ ghi phiên bản 2.0 với ngưỡng 0.50, còn cả 800 dòng T6 dùng 0.58 và nhật ký thay đổi không có phê duyệt tương ứng. Phát lại cho thấy 84 hồ sơ đổi đề xuất, trong đó 44 hồ sơ vẫn được nhân viên duyệt. Nếu chỉ giữ nhật ký vận hành, ta biết ngưỡng đã chạy nhưng thiếu mốc độc lập để xác minh cấu hình đã được duyệt.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: DI_GIOI_TINH (cảnh báo 0.85, dừng 0.80) đang áp trên điểm DI từng tháng. Mỗi tháng chỉ có khoảng 100 nữ nên KTC 95% rộng: T1 có DI 0.91 nhưng KTC [0.75, 0.99] đã chạm dưới 0.80, còn T5 có DI 0.83 với 283 nữ mà KTC [0.71, 0.96] vẫn chứa 0.80. Cần 362 ứng viên nữ (khoảng 4 tháng) mới phát hiện được DI = 0.80, nên nhóm muốn đổi sang luỹ kế 3 đến 4 tháng kèm KTC (cảnh báo khi cận dưới < 0.80, dừng khi cận trên < 0.80). Với TY_LE_KHOP (dừng 0.60), T6 có 0.66 không báo gì dù ngưỡng đã bị đổi, nên cần thêm kiểm tra cấu hình đang chạy với sổ mô hình.

## Nguồn đã kiểm lại

- [Sổ mô hình](../ket-qua/so-mo-hinh.json), [bảng sáu tháng](../ket-qua/theo-doi.md), [nhật ký thay đổi](../du-lieu/nhat-ky-thay-doi.csv), [cổng và phân quyền](../du-lieu/tom-tat-vong-doi-mo-hinh.md). Đã chạy `python scripts/tai_hien.py --thang T6` trên mô hình đã đăng ký.
- Phần Role 3 (`nguong.csv`, `nhat-ky-giam-sat.csv`, mục 2 và 4 của báo cáo, gồm cả việc đề xuất ngưỡng và xếp loại từng tháng) cùng mục B0, B1, B4 của Phần B do trợ lý AI Claude Code soạn theo yêu cầu của @emvuthosan, số liệu lấy từ [bảng sáu tháng](../ket-qua/theo-doi.md) và [cảnh báo](../ket-qua/canh-bao.md).
- Claude Code cũng điền tờ trả lời Phần C và đối chiếu mục 6 với văn bản gốc: [lệnh SEC 34-70694](https://www.sec.gov/litigation/admin/2013/34-70694.pdf) (¶19), [báo cáo NYDFS](https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf) (trang 2, 5, 6), [SR 11-7](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf) (trang 11, 13, 15).
