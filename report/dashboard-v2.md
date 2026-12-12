# Dashboard Hành Động v2 · Claude trong viết báo cáo lab

> Trạng thái: **đề xuất pilot, chưa đo**. Bằng chứng chẩn đoán lấy từ nhật ký các bài lab trước, không phải kết quả pilot.

## 1. Phạm vi

- **Công cụ:** Claude, dùng để soạn và sửa báo cáo lab.
- **Người dùng:** sinh viên viết báo cáo lab theo nhóm.
- **Người nhận đầu ra:** người chấm. **Người duyệt trước khi nộp:** một thành viên không viết phần đó.
- **Mục tiêu công việc:** báo cáo nộp đúng hạn, đạt rubric, mọi số liệu và nhận định truy được về nguồn.
- **Đơn vị quan sát:** một mục báo cáo (một phần có tiêu đề riêng). Một mục sửa nhiều lần vẫn tính một ca. Mục không dùng Claude được ghi riêng, không loại khỏi số liệu.

| Mã | Workflow | Bắt đầu | Đầu vào | Kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|
| W1 | Soạn nháp một mục báo cáo | Nhóm giao mục cho một người | Đề bài, rubric, ghi chú đã ẩn danh | Nháp đủ ý được gửi đi kiểm | Tạo số liệu, phỏng vấn, log |
| W2 | Kiểm và sửa nháp | Người kiểm nhận nháp | Nháp, nguồn, rubric | Mục được duyệt hoặc trả lại | Chấm điểm thay người chấm |
| W3 | Ghép và nộp báo cáo | Mọi mục đã duyệt | Các mục, checklist nộp | Link được nộp | Sửa sau hạn |

**Triệu chứng:** ở W2, sinh viên phải bỏ hoặc sửa nhiều phần do Claude soạn vì lệch phần được giao hoặc sai so với nguồn, và có lỗi chỉ lộ ra sau khi đã kiểm. Dấu hiệu đã thấy: 9/11 lượt dùng Claude ở hai bài lab nhóm trước có ghi điểm sai hoặc hời hợt (E1). Trong pilot, đếm theo mục: mục bị trả lại và mục còn lỗi sau khi duyệt.

## 2. Chẩn đoán · Khối A

### Quét năm vùng

| Vùng | Đánh dấu | Tín hiệu | Điều chưa biết |
|---|---|---|---|
| Sẵn sàng | Chưa đủ dữ liệu | Công việc có đầu ra và rubric rõ | Chưa có baseline của pilot; chưa rõ quy định dùng AI và dữ liệu nào được đưa vào |
| Workflow | Có tín hiệu | Claude làm vượt hoặc lệch phần được giao (E2) | Yêu cầu gửi Claude có nêu rõ phạm vi không |
| Con người | Chưa đủ dữ liệu | Chưa quan sát | Người viết không biết cách, hay biết nhưng bỏ qua vì gấp |
| Tin cậy | Có tín hiệu | Lỗi lọt qua nhóm và lộ muộn (E3) | Sót bao nhiêu, loại lỗi nào, và người kiểm có đối chiếu nguồn không |
| Đo lường | Có tín hiệu | Không ghi số mục phải viết lại hay lỗi nguồn; phải dựng lại từ nhật ký và lịch sử commit (E1) | Có lịch sử chỉnh sửa hoặc chat để đo lại không |

### Framework

- **Chuỗi kiểm soát tin cậy:** lỗi có thể lọt ở ba chỗ (trước, trong, sau khi AI tạo nháp). Khung này dẫn tới phiếu mục ở W1.1 và kiểm chéo có tiêu chí ở W2.2.
- **Mollick:** W1.1 và W2.2 là `Just Me`; W1.2 (tạo nháp) và W2.1 (liệt kê nhận định cần kiểm) là `Delegated`; không bước nào `Automated`. Vì vậy AI không được tự xác nhận nguồn.

### Khối A · Chẩn đoán và can thiệp

| Mã | Triệu chứng · vùng · workflow | Bằng chứng và nguyên nhân gốc | Framework và can thiệp | Phụ trách · dấu hiệu hoàn thành | Chỉ số |
|---|---|---|---|---|---|
| A1 | Claude làm lệch hoặc vượt phần được giao, phải bỏ hoặc sửa · Workflow · W1 | 3 lượt Claude viết hoặc điền ngoài phần cần làm (E2). **Nguyên nhân (suy luận):** yêu cầu không nêu phạm vi và cái đã có; nhật ký không lưu câu lệnh nên chưa kiểm trực tiếp được | Chuỗi kiểm soát (trước khi AI xử lý): thêm phiếu mục W1.1, ghi rõ phần cần làm và không làm | Người viết · mọi mục có phiếu trước khi tạo nháp | M1 |
| A2 | Lỗi trong nháp phát hiện muộn · Tin cậy · W2 | Định nghĩa bị Claude đổi mà nhóm không ai nhận ra trước khi đi phỏng vấn (E3). **Nguyên nhân (suy luận):** kiểm theo từng phần, không đối chiếu với nguồn gốc và các phần liên quan | Chuỗi kiểm soát (khi có đầu ra): chuẩn hóa kiểm chéo W2.2 (đối chiếu nguồn và các phần liên quan) | Người kiểm · mọi mục có kết quả duyệt hoặc trả lại kèm lý do | M2 |

**Cách kiểm lại hai nguyên nhân (trong 30 ngày đầu, khi đo baseline):** với mỗi mục, lưu câu lệnh đầu tiên gửi Claude và ghi người kiểm có mở nguồn gốc hay không.

- `A1` được ủng hộ nếu các mục bị lệch phần lớn có câu lệnh không nêu phạm vi. Nếu câu lệnh đã nêu rõ mà Claude vẫn làm lệch thì nguyên nhân nằm ở công cụ, phải đổi can thiệp.
- `A2` được ủng hộ nếu lỗi lọt phần lớn nằm ở mục không được đối chiếu nguồn. Nếu đã đối chiếu mà vẫn lọt thì xem lại thời gian và cách kiểm.

### Bằng chứng · rà các bài lab trước

Đo ngày 12/12/2026 từ nhật ký hỗ trợ AI của các bài lab trước. Đơn vị: một lượt giao việc cho Claude được ghi một dòng.

- **E1 · Tỷ lệ lượt có lỗi (bài nhóm Day 17 và Day 19):** 9/11 lượt có ghi điểm sai hoặc hời hợt (Day 17: 7/8; Day 19: 2/3).
- **E2 · Làm vượt hoặc lệch phần được giao (Day 17):** 3 lượt. Soạn cả loạt câu hỏi dù đã có transcript; viết cả phần ngoài vai được giao; điền vai cho cả ba người khi chưa hỏi nhóm.
- **E3 · Lọt qua nhóm (Day 17):** Claude đổi định nghĩa hai giả thuyết khi viết lại, tài liệu tồn tại hai định nghĩa và chỉ được phát hiện sau khi đã phỏng vấn.
- **Bổ sung:** nhật ký bài cá nhân Day 22–23 ghi 13 lỗi trong nháp Claude đã sửa. Một người được phỏng vấn ở Day 17 cho biết dùng Claude điền phân công nhưng vẫn phải tự kiểm lại (một người, không đại diện).
- **Hạn chế:** nhật ký do nhóm tự khai, AI soạn giúp; "điểm sai hoặc hời hợt" gồm cả lỗi nhỏ; nhóm lúc đó ba người, khác nhóm hai người hiện tại; công việc là bài lab nói chung, không chỉ viết báo cáo cuối. Đây là bằng chứng cho chẩn đoán, chưa phải baseline của pilot.

## 3. Workflow trước và sau

### AS-IS

| Bước | W1 · Soạn | W2 · Kiểm và sửa | W3 · Ghép và nộp |
|---|---|---|---|
| Làm gì | Người viết dán đề vào Claude, lấy bản trả lời làm nháp | Người viết sửa, người còn lại đọc kiểm | Một người ghép các mục và nộp |
| Bàn giao | Không có | Người còn lại kiểm chéo, chưa có tiêu chí chung | Gửi qua chat, không có điều kiện nhận |
| Khi AI sai | Không có cách chặn ở bước này | Phát hiện thì viết lại; đôi lúc sót | Lỗi sót đi thẳng vào bản nộp |

### TO-BE

| Bước | Ai làm | AI làm gì | Điều kiện qua bước |
|---|---|---|---|
| W1.1 Lập phiếu mục | Người viết | Không | Phiếu có: câu hỏi phải trả lời, phần không làm, tiêu chí rubric, nguồn và nội dung đã có |
| W1.2 Tạo nháp | Người viết | Claude soạn từ phiếu; chỗ thiếu căn cứ ghi `[THIẾU NGUỒN]` | Nháp đủ tiêu chí và không vượt phạm vi trong phiếu |
| W2.1 Tự kiểm | Người viết | Claude có thể liệt kê nhận định cần kiểm, không được tự xác nhận | Mỗi số liệu, nhận định có nguồn hoặc bị xóa |
| W2.2 Kiểm chéo | Người kiểm | Không | Số liệu, định nghĩa khớp nguồn và các mục liên quan thì duyệt; không thì trả lại kèm lý do |
| W3 Ghép và nộp | Nhóm trưởng (mục do nhóm trưởng viết thì thành viên còn lại rà) | Không | Chỉ ghép mục đã duyệt; đối chiếu lại nguồn từng mục, ghi lỗi vào sổ và sửa trước khi nộp; checklist đạt |

## 4. Bàn giao và kiểm soát

| Khi nào chuyển | Người chuyển → người nhận | Gửi gì | Hạn phản hồi | Nếu quá hạn |
|---|---|---|---|---|
| Xong W2.1 | Người viết → người kiểm | Phiếu mục, nháp, nguồn | 15 phút trong buổi lab | Người viết nhắc lại; mục chưa được kiểm thì chưa ghép |
| Người kiểm trả lại | Người kiểm → người viết | Đoạn lỗi và lý do | 15 phút | Hai người cùng quyết: viết tay hoặc bỏ đoạn |
| Mục được duyệt | Người kiểm → nhóm trưởng | Bản đã duyệt | Trước giờ ghép | Mục chưa duyệt không được ghép |

| Thời điểm | Kiểm soát | Người chịu trách nhiệm |
|---|---|---|
| Trước khi AI xử lý | Chỉ đưa dữ liệu được phép, đã ẩn danh; không có nguồn thì không yêu cầu AI khẳng định | Người viết |
| Khi có đầu ra | Nhận định nghe hợp lý nhưng không truy được nguồn thì bị chặn | Người kiểm |
| Sau khi dùng | Ghi lỗi vào sổ lỗi chung của nhóm; cùng một loại lỗi lặp 2 lần thì sửa mẫu phiếu | Nhóm trưởng |

**Đường lui:** Claude không truy cập được, hoặc một mục bị trả lại 2 lần, thì người viết viết tay từ phiếu mục và nguồn.

## 5. Lộ trình 30–60–90 ngày

| Mốc | Việc phải xong | Phụ trách | Dữ liệu cần xem | Điều kiện qua | Nếu không qua |
|---|---|---|---|---|---|
| Ngày 30 (11/01/2027) | Đo baseline theo cách làm cũ; thống nhất mẫu phiếu và sổ lỗi | Bùi Anh Dũng đo; nhóm trưởng chốt mẫu | Ít nhất 10 mục theo AS-IS, kèm câu lệnh đầu tiên và ghi chú đối chiếu nguồn | Có baseline, cách tính thống nhất và kết luận về `A1`, `A2` | Đo thêm, chưa đổi quy trình |
| Ngày 60 | Chạy TO-BE trên một báo cáo lab | Người viết, người kiểm | Phiếu, sổ lỗi, thời gian mỗi mục | Ít nhất 80% số mục đi đủ bước; không nhận định thiếu nguồn nào lọt bản nộp | Sửa bước bị bỏ qua, chạy lại |
| Ngày 90 | So trước và sau, quyết định mở rộng | Cả nhóm | Chỉ số ở Khối B | Đạt ngưỡng ở Khối B và không có sự cố dữ liệu | Quay về viết tay ở loại mục không đạt |

## 6. Chỉ số và mốc quyết định · Khối B

| Trường | M1 · Duyệt ngay lần đầu | M2 · Lỗi lọt sau duyệt |
|---|---|---|
| Cấp, nối với | Sản phẩm · `A1` | Workflow · `A2` |
| Công thức (%) | Số mục có nháp Claude được duyệt ngay lần kiểm đầu / số mục có nháp Claude đã kiểm lần đầu | Số mục đã duyệt còn ít nhất một lỗi / số mục đã duyệt |
| Kỳ đo | Mỗi báo cáo lab; chốt ở ngày 30, 60, 90 | Mỗi báo cáo lab; chốt ở ngày 30, 60, 90 |
| Baseline | `Chưa đo`. Bùi Anh Dũng đo trên ít nhất 10 mục làm theo AS-IS, trước 11/01/2027 | `Chưa đo`. Cùng mẫu, cùng người đo, cùng hạn |
| Target (ngày 90) | Từ 70% trở lên và cao hơn baseline | Tối đa 10% và không cao hơn baseline |
| Ngưỡng xấu | Dưới 70% hoặc không cao hơn baseline | Trên 10% |
| Dữ liệu đo | Sổ lỗi: mã mục, có dùng Claude không, kết quả kiểm lần đầu, lý do trả lại | Sổ lỗi: mã mục, lỗi tìm thấy khi rà lúc ghép hoặc sau khi nộp, loại lỗi |
| Owner | Bùi Anh Dũng | Bùi Phước Anh |
| Hành động khi xấu | Đọc lý do trả lại, sửa mẫu phiếu mục; loại mục vẫn bị trả lại thì viết tay | Rà lại toàn bộ mục trước khi nộp, siết tiêu chí kiểm chéo W2.2 |

**Quy tắc tính**

- **Lỗi** gồm: số liệu, trích dẫn hoặc nhận định không truy được nguồn hoặc sai so với nguồn; định nghĩa lệch giữa các mục; thiếu tiêu chí rubric; viết lệch hoặc vượt phạm vi.
- Baseline và pilot dùng cùng định nghĩa lỗi, cùng bước rà lúc ghép. Ở baseline, "được duyệt" nghĩa là người còn lại đã đọc kiểm, chấm theo danh sách lỗi trên.
- Mục không dùng Claude ghi riêng, không tính vào M1. Mẫu số bằng 0 thì ghi "không tính được", không ghi 0%.

### Luật quyết định

Xét theo thứ tự từ trên xuống. M1 tốt mà M2 xấu thì **ưu tiên M2: Sửa**.

| Thứ tự | Điều kiện | Khi nào xét | Quyết định và hành động | Người làm · kiểm lại |
|---|---|---|---|---|
| 1 | Dữ liệu cá nhân hoặc dữ liệu không được phép bị đưa vào Claude hay repo; hoặc số liệu, trích dẫn, nguồn bịa lọt vào bản nộp | Ngay khi phát hiện | **Dừng:** ngừng dùng Claude, viết tay từ phiếu mục và nguồn, gỡ hoặc đính chính nội dung | Người phát hiện báo nhóm trưởng · chỉ thử lại khi đã sửa kiểm soát và cả nhóm đồng ý |
| 2 | M2 trên 10% | Mỗi báo cáo | **Sửa:** không mở rộng, sửa bước kiểm, chạy lại trên báo cáo kế tiếp | Bùi Phước Anh · báo cáo kế tiếp |
| 3 | M1 dưới 70% hoặc không cao hơn baseline | Ngày 60 và 90; dưới 50% thì sửa ngay | **Sửa:** đổi mẫu phiếu mục, chạy lại | Bùi Anh Dũng · báo cáo kế tiếp |
| 4 | Chưa có baseline hoặc dưới 10 mục dùng Claude | Mỗi mốc | **Chưa đủ bằng chứng:** tiếp tục đo, không mở rộng | Bùi Anh Dũng · mốc kế tiếp |
| 5 | M1 và M2 đều đạt target, không có sự cố ở dòng 1 | Ngày 90 | **Tiếp tục** và được mở rộng sang báo cáo lab khác | Cả nhóm · xét lại sau mỗi báo cáo |
