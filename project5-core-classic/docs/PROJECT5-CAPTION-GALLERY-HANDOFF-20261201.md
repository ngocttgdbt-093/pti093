# Bàn giao dự án 05 — Sửa thuyết minh nhóm và chuyển ảnh phóng to

Ngày 01/12/2026. Đây là ghi chú để chuẩn hoá hai tính năng vào Core dùng chung.

## Mã đã hợp nhất của hai ứng dụng

| Ứng dụng | Mã nguồn cố định | Thay đổi |
| --- | --- | --- |
| GHÉP ẢNH 093 | [index.html tại fef4d5f](https://github.com/ngocttgdbt-093/pti093/blob/fef4d5f02ac13df6c88bc9933606358d71837190/index.html) | [PR #32](https://github.com/ngocttgdbt-093/pti093/pull/32) |
| GHÉP ẢNH PTI | [index.html tại c44818f](https://github.com/ngocttgdbt-093/pti/blob/c44818f8267b139a914a70d4811e7362062509ba/index.html) | [PR #19](https://github.com/ngocttgdbt-093/pti/pull/19) |

## Hành vi cần giữ khi đưa vào Core

- Mở hộp thuyết minh nhóm qua ô thuyết minh, nút trên thanh công cụ hoặc menu hiện có. Nếu các ảnh đã chọn có cùng nội dung, điền sẵn nội dung đó, giữ xuống dòng và đặt con trỏ ở cuối. Với nội dung khác nhau, mở ô trống.
- Chốt danh sách ID của từng vị trí ảnh ngay khi mở hộp. Áp dụng bằng nút hoặc Enter, kể cả khi cùng một tệp ảnh có nhiều vị trí riêng. Shift+Enter xuống dòng. Enter trong lúc bộ gõ đang ghép ký tự không được xác nhận. Hủy không ghi dữ liệu. Nếu ID đã thay đổi hoặc mất, dừng cập nhật cả nhóm. Khi thành công, dùng bộ chuẩn hóa thuyết minh hiện có, tự bỏ chọn, cập nhật giao diện và gọi lưu nháp của app.
- Nút con mắt mở đúng ảnh trong mục đang chỉnh sửa, kèm thuyết minh của ảnh đó nếu có. Mũi tên mờ và phím trái/phải chuyển theo thứ tự hiện tại. Ẩn mũi tên không khả dụng ở ảnh đầu hoặc cuối. Một ảnh thì ẩn cả hai. Giữ góc xoay, cuộn thuyết minh dài, đóng bằng nút hoặc Escape, trả tiêu điểm về nút mở và thu hồi URL ảnh.
- Đưa thao tác xử lý ảnh và thuyết minh vào các mô-đun Core hiện có. Giao diện Classic và Modern gọi chung logic. Hai app tiếp tục dùng đường lưu hiện có và cấu hình dữ liệu riêng.

## Kiểm thử khi tích hợp

Dùng ảnh mẫu, chọn ba ảnh có thuyết minh giống nhau và sửa bằng Enter. Chọn nhóm nội dung khác nhau, rồi lưu bằng nút. Kiểm tra chỉ ảnh đã chọn thay đổi, nhóm được bỏ chọn và dữ liệu vẫn khôi phục sau F5 theo cơ chế của app. Thử nội dung nhiều dòng, Hủy, bộ gõ tiếng Việt và các vị trí lặp tệp.

Kiểm tra ảnh đầu, giữa, cuối, một ảnh, ảnh thiếu thuyết minh, ảnh xoay 90° và thứ tự sau kéo đổi vị trí. Thử trên Classic và Modern, bằng chuột, bàn phím và thao tác chạm. Chạy lại hồi quy xuất PDF và lưu nháp của từng app.

Trạng thái dự án 05: đã ghi yêu cầu và mã tham chiếu. Việc tích hợp và nghiệm thu trong Core dùng chung là hạng mục tiếp theo.
