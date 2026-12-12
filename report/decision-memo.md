# Memo quyết định · Claude trong viết báo cáo lab

**Quyết định: Tiếp tục ở mức pilot, chưa mở rộng.** Đây là đề xuất có điều kiện, chưa có số đo pilot. Chi tiết ở [Dashboard Hành Động v2](dashboard-v2.md).

## Triệu chứng và nguyên nhân

Ở bước kiểm và sửa nháp (W2), sinh viên phải bỏ hoặc sửa nhiều phần do Claude soạn, và có lỗi chỉ lộ ra sau khi đã kiểm. Hai nguyên nhân dưới đây là suy luận, sẽ kiểm lại khi đo baseline:

- **A1 (W1):** yêu cầu gửi Claude không nêu phạm vi và nội dung đã có.
- **A2 (W2):** nháp được kiểm theo từng phần, không đối chiếu với nguồn gốc và các phần liên quan.

## Bằng chứng và framework

Nhật ký hai bài lab nhóm trước ghi điểm sai hoặc hời hợt ở 9/11 lượt dùng Claude, trong đó có 3 lượt làm vượt hoặc lệch phần được giao và một định nghĩa bị đổi mà chỉ phát hiện sau khi đã phỏng vấn. Số liệu này do nhóm tự khai, gồm cả lỗi nhỏ, **không phải baseline của pilot**.

Chuỗi kiểm soát tin cậy chỉ ra cần thêm chốt chặn trước khi tạo nháp và khi kiểm nháp. Phân vai theo Mollick giữ việc xác nhận nguồn cho người, không giao cho AI.

## Can thiệp chính

- **A1:** người viết lập phiếu mục trước khi tạo nháp, ghi rõ phần cần làm, phần không làm và nguồn. Xong khi mọi mục đều có phiếu.
- **A2:** người không viết mục đó kiểm chéo với nguồn và các mục liên quan; rà lại một lần nữa lúc ghép. Xong khi mọi mục có kết quả duyệt hoặc trả lại kèm lý do.

## Căn cứ và điều kiện đổi quyết định

Chọn pilot vì phạm vi nhỏ, có người duyệt mọi đầu ra và có đường lui là viết tay. `M1` (duyệt ngay lần đầu) và `M2` (lỗi lọt sau duyệt) đều chưa đo.

- **Dừng ngay:** lộ dữ liệu, hoặc số liệu, trích dẫn, nguồn bịa lọt vào bản nộp.
- **Sửa:** `M2` trên 10%; hoặc `M1` dưới 70% hay không cao hơn baseline ở ngày 60 và 90 (dưới 50% thì sửa ngay). Khi hai chỉ số trái chiều, `M2` được ưu tiên.
- **Mở rộng:** ở ngày 90, `M1` và `M2` đều đạt target, có baseline, ít nhất 10 mục dùng Claude và không có sự cố dừng.

## Việc tiếp theo

| Việc | Người làm | Hạn | Kiểm lại bằng |
|---|---|---|---|
| Chốt mẫu phiếu mục và sổ lỗi | Bùi Phước Anh | Trước báo cáo lab kế tiếp | Mẫu nằm trong repo hoặc tài liệu chung của nhóm |
| Đo baseline ít nhất 10 mục, lưu câu lệnh đầu tiên và ghi chú đối chiếu nguồn | Bùi Anh Dũng | 11/01/2027 | Sổ lỗi có đủ `M1`, `M2` và kết luận về `A1`, `A2` |
| Chạy TO-BE trên một báo cáo lab | Cả nhóm | 10/02/2027 | Ít nhất 80% số mục đi đủ bước, không nhận định thiếu nguồn nào lọt bản nộp |
| So trước và sau, quyết định mở rộng | Cả nhóm | 12/03/2027 | `M1`, `M2` theo luật quyết định |

## Sử dụng AI

Claude soạn nháp dashboard và memo; phần chỉ số và quyết định được soạn từ các lựa chọn của Bùi Anh Dũng về cách rà lỗi, ngưỡng, điều kiện dừng và người đo. Bùi Anh Dũng giữ nguyên bản nháp sau khi rà, kiểm lại bằng cách đối chiếu rubric, xem công thức `M1`, `M2` và so số liệu, nguyên nhân với mục 2 của dashboard.
