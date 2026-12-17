# Nhật ký giữ - sửa - loại bỏ: trang đặt móc khóa Len Sợi Nhỏ

Họ tên: Phạm Danh Quốc Anh
Lớp: HN-KS25-CNTT4

Mỗi dòng là một đoạn mã bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn thấy khi thử: tên mục của script, thông báo của trình kiểm, ô mà trình duyệt dừng lại khi bấm gửi, vai trò và số vùng trong ngăn Accessibility.

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<form action="/dat-moc-khoa" method="post">` (dòng 53) | Giữ | Đơn hàng có họ tên, số điện thoại: dữ liệu cá nhân không nằm trên địa chỉ và lịch sử | Đổi tạm sang `get`, mở tệp trực tiếp, gửi thử: địa chỉ hiện `ho_ten=...`; trả lại `post` thì địa chỉ không có dữ liệu |
| `<input type="tel" id="so-dien-thoai" name="so_dien_thoai" pattern="0[0-9]{10}" placeholder="0912345678" required>` (dòng 65) → sửa thành `pattern="0[0-9]{9}"` | Sửa | `0[0-9]{10}` bắt buộc 11 chữ số, trái với số di động 10 chữ số và ví dụ `0912345678`; khách nhập số 10 chữ số hợp lệ sẽ bị chặn không gửi được đơn, Vân thiếu số điện thoại khách để gọi giao hàng | Gửi thử với số 10 chữ số trước khi sửa: trình duyệt dừng tại ô Số điện thoại và báo không khớp định dạng; sửa thành `pattern="0[0-9]{9}"` và gửi thử lại: qua kiểm tra định dạng và chuyển sang `/dat-moc-khoa` |
| `<label for="ho-ten">Họ tên</label>` và `<input type="text" id="ho-ten" name="ho_ten" minlength="2" required>` (dòng 55–56) | Giữ | Nhãn liên kết đúng `id="ho-ten"`, có `minlength="2"` và `required`, giữ nguyên `name="ho_ten"` | Bấm vào chữ "Họ tên": con trỏ nhảy vào ô nhập Họ tên; ngăn Accessibility hiển thị vai trò `textbox` và tên `Họ tên` |
| `<label for="thu-dien-tu">Email</label>` và `<input type="email" id="thu-dien-tu" name="email" placeholder="ten@example.com" required>` (dòng 59–60) | Giữ | Nhãn khớp `id="thu-dien-tu"`, kiểu `email` kèm `required`, giữ nguyên `name="email"` | Bấm vào chữ "Email": con trỏ vào ô Email; ngăn Accessibility hiển thị vai trò `textbox` và tên `Email` |
| `<label for="so-dien-thoai">Số điện thoại</label>` và `<input type="tel" id="so-dien-thoai" name="so_dien_thoai" ...>` (dòng 64–65) | Giữ | Nhãn `for="so-dien-thoai"` khớp `id="so-dien-thoai"`, giữ nguyên `name="so_dien_thoai"` và `placeholder="0912345678"` | Bấm vào chữ "Số điện thoại": con trỏ vào ô Số điện thoại; ngăn Accessibility hiển thị vai trò `textbox` và tên `Số điện thoại` |
| `<label for="mau">Mẫu</label>` và `<select id="mau" name="mau">` (dòng 68–73) | Giữ | Nhãn khớp `id="mau"`, giữ nguyên `name="mau"` và các giá trị `con_meo`, `qua_bo`, `dam_may` | Bấm vào chữ "Mẫu": tập trung vào ô chọn Mẫu; ngăn Accessibility hiển thị tên `Mẫu` |
| `<label for="so-luong">Số lượng</label>` và `<input type="number" id="so-luong" name="so_luong" min="1" max="5" value="1" required>` (dòng 75–76) | Giữ | Nhãn khớp `id="so-luong"`, giới hạn `min="1"` đến `max="5"`, giữ nguyên `name="so_luong"` | Bấm vào chữ "Số lượng": con trỏ vào ô Số lượng; ngăn Accessibility hiển thị vai trò `spinbutton` và tên `Số lượng` |
| `<input type="radio" id="nhan-tai-lop" name="cach_nhan" value="tai_lop" required>` `<label for="nhan-tai-lop">Nhận tại lớp</label>` và `<input type="radio" id="giao-tan-noi" name="cach_nhan" value="giao_tan_noi">` `<label for="giao-tan-noi">Giao tận nơi</label>` (dòng 79–84) | Giữ | Hai nút radio cùng `name="cach_nhan"`, mỗi nút có `id` riêng khớp `for` của nhãn, giữ nguyên giá trị `tai_lop` và `giao_tan-noi` | Bấm vào chữ "Nhận tại lớp" hoặc "Giao tận nơi": chọn đúng nút radio tương ứng; ngăn Accessibility hiển thị vai trò `radio` và tên trùng chữ nhãn |
| `<label for="ghi-chu">Ghi chú</label>` và `<textarea id="ghi-chu" name="ghi_chu" maxlength="150"></textarea>` (dòng 86–87) | Giữ | Nhãn khớp `id="ghi-chu"`, có `maxlength="150"`, giữ nguyên `name="ghi_chu"` | Bấm vào chữ "Ghi chú": con trỏ vào ô Ghi chú; ngăn Accessibility hiển thị vai trò `textbox` và tên `Ghi chú` |
| `<header>`, `<nav class="menu">`, `<main>`, `<aside id="hoi-dap">`, `<footer>` (dòng 8–16, 17, 102, 105) | Giữ | Đủ 5 vùng ngữ nghĩa đúng phạm vi Session 01, không dùng `role` chưa học, giữ nguyên toàn bộ nội dung trang | Ngăn Accessibility hiển thị 5 vùng; W3C Validator báo 0 lỗi, 0 cảnh báo; script báo các mục quy tắc chung đạt |

## Công cụ nào thấy vấn đề nào

| Vấn đề (dòng) | Script | Trình kiểm W3C | Gửi thử biểu mẫu | Ngăn Accessibility |
|---|---|---|---|---|
| `pattern="0[0-9]{10}"` chặn số điện thoại 10 chữ số (dòng 65) | Không thấy | Không thấy | Thấy (trình duyệt dừng tại ô Số điện thoại và chặn gửi khi nhập số 10 chữ số) | Không thấy lỗi cú pháp (vai trò `textbox`, tên `Số điện thoại`) |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Nhờ rà soát mã nguồn `trang-ai.html` theo quy tắc Session 01 – Session 03, giải thích lý do trình duyệt chặn gửi biểu mẫu ở ô số điện thoại và điền sẵn nhật ký.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Giữ cấu trúc thẻ ngữ nghĩa, các nhãn `<label for="...">`, tên trường `name`, giá trị gửi đi và sửa `pattern="0[0-9]{10}"` thành `pattern="0[0-9]{9}"`. Tôi mở tệp trực tiếp trên trình duyệt, bấm từng nhãn, điền dữ liệu hợp lệ và thử gửi biểu mẫu bằng số điện thoại 10 chữ số để xác nhận trình duyệt cho gửi đi và vẫn chặn số sai định dạng.
- Đề xuất tôi loại, và vì sao: Không thêm `role="..."`, CSS, JavaScript hoặc xóa thuộc tính kiểm tra/đổi câu chữ trang vì `role` chưa học, xóa thuộc tính sẽ cho khách nhập sai lọt qua, và đề bài yêu cầu giữ nguyên nội dung cùng giá trị gửi đi.