# FTS4 · Phân công Ngày 11 — Quản trị vòng đời DriverFast 2.0

**Mục tiêu chung.** Trong sáu tháng vận hành, chứng minh phiên bản nào đã được duyệt, khi nào mô hình cần can thiệp, ai có quyền quyết định và cách tái hiện quyết định cho người khiếu nại. Phần A chiếm 60 điểm, B bắt buộc chiếm 40 điểm. Capstone thuộc Checkpoint 3. Phần C tự chọn, tối đa +10 và tổng vẫn giới hạn ở 100. Xem [rubric](RUBRIC.md), [mốc kiểm tra](CHECKPOINTS.md) và [cách nộp](SUBMISSION.md).

| Người phụ trách | Đầu ra để người sau dùng |
|---|---|
| R1 · @LETHESHIYING | Năm cổng, mô hình v2 và lịch sử chuyển giai đoạn cho R2 và R3. Charter và báo cáo tổng hợp cho cả nhóm. |
| R2 · @kienHD03 | Hồ sơ tái hiện và chứng cứ T6 cho R1, điểm bắt đầu thay đổi theo CUSUM cho R4. |
| R3 · đề xuất @emvuthosan | Bảng ngưỡng, mức cảnh báo từng tháng, số liệu giám sát và quyền can thiệp cho R1 và R4. |
| R4 · đề xuất @bngcVu | Hồ sơ đăng ký trước, kiểm định đa giả thuyết, đối chiếu ca thật và ma trận tám kiểm soát. |

Hai tên đề xuất lấy từ danh sách FTS4 Ngày 10. Bảng luân phiên người gõ, đọc và chạy nằm trong [TEAM.md](TEAM.md). Người thứ tư kiểm tra chéo bằng chứng. Các mục dưới đây chỉ rõ ai giữ nội dung khi nhiều người cùng sửa một file.

## Role 1 · Cổng, sổ mô hình và đề xuất cho Ủy ban

1. **G1–G5.** Đối chiếu từng dòng [bảng cổng](ngay-11/cong-phe-duyet.csv) với danh mục bằng chứng và thẩm quyền. G3 do KD ký báo cáo kiểm định. G4 do UB_AI quyết định đưa mô hình cấp 3 vào vận hành.
2. **Bàn giao sổ.** Bản 2.0 đã được huấn luyện và đăng ký. Dùng `python scripts/dang_ky.py xem` để đọc bốn bước, gồm lần từ chối. R2 dùng ngưỡng 0.50 trong sổ để phát lại. R3 dùng phiên bản và mức duyệt kiểm định để tính độ lệch.
3. **Báo cáo.** Phụ trách mục 1 và 5 trong [báo cáo](ngay-11/bao-cao-vong-doi.md), mục 5 của [tờ trả lời B](ngay-11/lab-11-phan-b/tra-loi.md) và [ghi chép lab](ngay-11/lab-11.md). Giữ riêng đề xuất hành động và quyết định Ủy ban thực sự ghi vào sổ.
4. **Charter.** Đã kế thừa bản Ngày 10 và bổ sung năm nội dung Ngày 11. Sau bàn giao của R3, đối chiếu bốn cặp ngưỡng, người dừng, thời hạn phản ứng và hành động. Ghi câu phản tư thứ ba trong ghi chép từ ngưỡng nhóm thực sự đã chọn và số liệu quan sát.
5. **Điều kiện chốt.** Chạy `python scripts/kiem_cong.py`. Đối chiếu mã băm trong mục 1 với sổ, ba hành động mục 5 với kết quả R2 và R3, tám kiểm soát với R4.

## Role 2 · Kiên 03 — Tái hiện và điều tra

1. Đọc [khiếu nại](du-lieu/tranh-chap.md), điền V1–V8 trong [tai-hien.csv](ngay-11/tai-hien.csv). Với mỗi vật chứng, giải thích có cần giữ để tái hiện quyết định tại thời điểm đó hay không. Chạy `python scripts/kiem_tai_hien.py`.
2. Chạy `python scripts/tai_hien.py --thang T5` và `python scripts/tai_hien.py --thang T6`. Chọn một mã từ đầu ra T6, ví dụ `python scripts/tai_hien.py --quyet-dinh Q04002`. Đối chiếu mã băm, điểm, ngưỡng đã dùng, ngưỡng được duyệt, đề xuất và quyết định cuối. Ghi rõ mẫu số khi so sánh hai giới.
3. Viết **mục 3 báo cáo**. Bàn giao cho R1 mã quyết định, số hồ sơ đổi đề xuất, số nhân viên vẫn duyệt và nơi phải ghi phê duyệt thay đổi. R4 dùng phần này cho kiểm soát quản lý thay đổi.
4. **Sau commit B0**, chạy `python scripts/kiem_dinh.py cusum`. Điền **B3** với mã bắt đầu ước lượng ở T4/T6, báo động thiếu đối chứng và ý nghĩa của ARL0. Bàn giao tệp sinh ra cùng phần diễn giải cho R4.

## Role 3 · Ngưỡng, sáu tháng giám sát và công bằng

1. Đọc [ba biểu đồ](du-lieu/ba-bieu-do.md), điền ba dòng đầu [nguong.csv](ngay-11/nguong.csv). Ghi lý do chọn từng ngưỡng, chiều tốt/xấu, chức danh được dừng và hành động. Chạy `python scripts/kiem_nguong.py`.
2. Đọc kết quả `python scripts/theo_doi.py`, điền dòng thứ tư cho độ lệch **tuyệt đối** của tỷ lệ duyệt so với kiểm định. Chạy `python scripts/ap_nguong.py`. Bàn giao bốn cặp số đã chọn cho R1 để đồng bộ Charter.
3. Điền [nhật ký sáu tháng](ngay-11/nhat-ky-giam-sat.csv) từ dòng mức nặng nhất trong `ket-qua/canh-bao.md`. Từng tháng phải có loại, hành động, người quyết định và số liệu giải thích. Đối chiếu mã thay đổi nguồn khi có.
4. Viết **mục 2 và 4 báo cáo**. Phân biệt tỷ lệ khớp với tỷ lệ nhân viên đảo đề xuất. Ghi ai xử lý từng hồ sơ, ai được dừng mô hình, hạn phản ứng, điều kiện huấn luyện lại và ngừng dùng. Gửi R1 một ngưỡng ban đầu mà nhóm muốn sửa cùng bằng chứng định lượng.
5. **Sau commit B0**, chạy `python scripts/kiem_dinh.py psi-null` và `python scripts/kiem_dinh.py co-mau`. Điền **B1 và B4** với phân vị, tháng bác bỏ, khoảng tin cậy và cỡ mẫu. Bàn giao cả hai file sinh ra cho R4.

## Role 4 · Ca thật, đăng ký trước và ma trận

1. Đọc [ca thật](ngay-11/ca-that.md) và nguồn gốc SEC, NYDFS, SR 11-7. Viết **mục 6 báo cáo**. Mỗi con số cần có vị trí đối chiếu trong nguồn và liên hệ cụ thể với DriverFast.
2. **Điểm chặn của B.** Mời cả nhóm xác định H0, H1, α và chiều kiểm định cho bốn câu. Điền **B0**, commit riêng thay đổi của mục này trước khi bất kỳ ai chạy `kiem_dinh.py`. Nếu B5 đang có thay đổi local của R1, dùng `git add -p` chọn riêng hunk B0 và xem `git diff --cached` trước commit. Báo mã commit cho R2 và R3.
3. Chạy `python scripts/kiem_dinh.py da-kiem`, điền **B2** và giải thích vì sao số báo động thay đổi sau Bonferroni/BH. Kiểm tra B1–B5 và đủ bốn báo cáo `ket-qua/phan-b-*.md` cùng tờ trả lời. B6–B8 là bài đọc không chấm điểm.
4. Điền [ma trận](capstone/khung-ai/ma-tran-kiem-soat.csv) cho G1–G5, GS, TD, NG. Mỗi dòng cần chức danh có thẩm quyền, bằng chứng gọi được tên, công cụ và tần suất. Dùng bảng cổng của R1, vết điều tra của R2 và ngưỡng của R3. Chạy `python scripts/kiem_ma_tran.py`. Ghi tên nhóm đọc chéo khi có xác nhận.
5. Nếu cả nhóm làm C, xem [hướng dẫn C](ngay-11/lab-11-phan-c/README.md), chạy `python scripts/nang_cao.py tat-ca` và dùng đúng mẫu trả lời của phần C.

## Ghép bài và nộp

- **Trình tự.** Sổ v2 → tái hiện và giám sát → ngưỡng và cảnh báo → báo cáo, Charter, ma trận. Riêng B theo thứ tự giả thuyết → commit B0 → chạy kiểm định → giải thích. Các lệnh trong tài liệu dùng `python` theo máy Windows đã kiểm tra.
- **Git.** Làm trên fork nhóm. Trước khi đẩy, kiểm tra `git status --short` và `git diff --cached`. Khi cùng sửa báo cáo hoặc Phần B, stage đúng mục được giao bằng `git add -p`. Giữ lịch sử sổ đăng ký, các file do script sinh trong `ket-qua/` và commit đăng ký trước.
- **Kiểm tra cuối.** Chạy `python -m labkit`, `python -m labkit --phan-b` và `python -m labkit --capstone`. R1 so từng số trong báo cáo với file kết quả. R4 đối chiếu rubric, gồm mục ca thật và tám kiểm soát.
- **Cá nhân.** Mỗi người ghi đóng góp và điều thực sự học được vào TEAM, nộp link fork trên LMS, làm phiếu ra lớp và bài viết tối đa 400 chữ theo [handout 27](docs/handouts/27-phieu-ra-lop-va-bai-ve-nha.md).
