# AI VNEDU Tự Động (dùng Gemini web)

Công cụ hỗ trợ giáo viên viết **nhận xét trên VNEDU** bằng **Gemini** (tài khoản Gemini của chính mình, **không cần API key**).
Bấm một nút: công cụ đọc mức đạt, nhờ Gemini viết nhận xét, rồi tự ghi vào từng em.

## Tính năng
- **Nút 1, Nhận xét môn học:** đọc mức T/H/Đ/C trong bảng môn học và ghi nhận xét vào từng em.
- **Nút 2, Nhận xét năng lực - phẩm chất:** đọc các ô trong cửa sổ đang mở của một học sinh và ghi nhận xét vào từng ô.
- **Tin học và Công nghệ lớp 3, 4, 5:** chọn lớp và tick các **bài học** (sách *Kết nối tri thức với cuộc sống*) để nhận xét bám sát nội dung đã dạy, không nhắc tên bài hay lớp trong nhận xét.
- Tự dán và gửi sang Gemini, tự đọc kết quả, tự ghi vào VNEDU.
- Ghi xong: tự **xóa cuộc trò chuyện** trên Gemini, tự **đóng cửa sổ Gemini**, tự **thu gọn bảng** (tắt từng việc được trong mục Tùy chọn).
- Chỉ gửi mức T/H/Đ/C kèm số thứ tự (HS1, HS2...), **không gửi tên học sinh**.

## Cài đặt (làm một lần)
1. Cài tiện ích **Tampermonkey** từ Chrome Web Store (hoặc Edge Add-ons).
2. Vào `chrome://extensions`, bấm **Chi tiết** ở Tampermonkey, bật **Allow User Scripts** (Cho phép tập lệnh người dùng). Nếu không thấy mục này thì bật **Chế độ nhà phát triển** ở góc trên bên phải.
3. Bấm vào liên kết dưới đây, Tampermonkey sẽ hiện nút **Cài đặt** (Install):

   **[Cài đặt AI VNEDU Tự Động](https://raw.githubusercontent.com/kim8592/nhanxetvnedu/main/vnedu-gemini-web.user.js)**

4. Mở VNEDU, nhấn **F5**. Thấy **logo KT** ở góc dưới bên phải màn hình là cài thành công.
5. Đăng nhập sẵn tài khoản **Gemini** (gemini.google.com) trên cùng trình duyệt.

## Cách dùng
**Nhận xét môn học (nút 1)**
1. Mở bảng nhập đánh giá môn học (đang hiện cột mức T/H/Đ/C).
2. Bấm logo KT. Nếu là Tin học hoặc Công nghệ, chọn môn, chọn lớp và tick các bài đã học. Các môn khác để "Chung (mọi môn học)".
3. Nhập ghi chú nếu cần, bấm **📘 1. NHẬN XÉT MÔN HỌC**.

**Nhận xét năng lực - phẩm chất (nút 2)**
1. Mở cửa sổ nhập năng lực - phẩm chất và nhấn vào **một học sinh cụ thể**.
2. Bấm logo KT, bấm **📐 2. NHẬN XÉT NĂNG LỰC - PHẨM CHẤT**.

Cửa sổ Gemini nhỏ sẽ tự mở. Chờ đến khi VNEDU báo **HOÀN THÀNH**. Sau đó **đọc lại nhận xét** trước khi lưu trên VNEDU.

Nếu Gemini không tự gửi được, nội dung đã được sao chép sẵn: qua Gemini nhấn **Ctrl+V** rồi **Enter**. Mở mục **⚙️ Tùy chọn / ghi thủ công** nếu cần dán kết quả bằng tay.

## Cập nhật
Công cụ tự kiểm tra bản mới. Muốn cập nhật ngay: Tampermonkey → **Bảng điều khiển** → tick chọn script → **Kiểm tra cập nhật**.

## Gỡ lỗi thường gặp
| Hiện tượng | Cách xử lý |
|---|---|
| Không thấy logo KT | Kiểm tra bước 2 (Allow User Scripts), công tắc của script trong Tampermonkey đã bật chưa, rồi F5 |
| Báo "Không tìm thấy bảng điểm Năng lực - Phẩm chất" | Mở cửa sổ năng lực - phẩm chất và nhấn vào một học sinh cụ thể trước khi bấm nút 2 |
| Báo "Không tìm thấy mức đạt T, H, Đ, C" | Mở đúng bảng môn học đang hiện cột mức đạt rồi bấm nút 1 |
| Gemini không tự gửi | Nội dung đã sao chép sẵn, qua Gemini Ctrl+V rồi Enter |
| Báo "chưa xóa được cuộc trò chuyện" | Gemini có thể đã đổi giao diện, tự xóa bằng tay hoặc báo tác giả |
| Ô đỏ "AI VNEDU lỗi" | Chụp màn hình gửi tác giả |

## Lưu ý
- Công cụ là sản phẩm hỗ trợ, **không phải của VNPT hay Google**. Giáo viên chịu trách nhiệm nội dung nhận xét cuối cùng.
- Khi VNEDU hoặc Gemini đổi giao diện, công cụ có thể cần cập nhật.

Tác giả: Trần Trọng Kim
