# 🔍 Ứng Dụng So Sánh Văn Bản

Một ứng dụng web Single-Page thuần (Vanilla HTML5, CSS3, JavaScript) chạy trực tiếp trên trình duyệt, giúp phát hiện và trực quan hoá chính xác từng điểm khác biệt giữa hai văn bản hoặc hai tập tin dữ liệu với hiệu năng cao.

---

## ✨ Tính Năng Nổi Bật

* **Thuật toán so sánh LCS thông minh (Longest Common Subsequence):**
  * Tự động thu hẹp tiền tố/hậu tố chung, định vị chính xác vị trí thêm mới (Insert) và xoá bỏ (Delete) mà không bị lệch dòng hay lệch vị trí chuỗi.
  * Hỗ trợ 2 chế độ linh hoạt: **So sánh theo cụm từ (Word level)** và **So sánh chi tiết từng ký tự (Character level)**.

* **Bộ lọc tiền xử lý & Chuẩn hoá Unicode chuyên sâu:**
  * Tự động chuẩn hoá bảng mã tiếng Việt **Unicode Dựng sẵn (NFC)**, xoá bỏ hiện tượng nhận diện sai giữa Unicode Tổ hợp (NFD) và Dựng sẵn.
  * Tự động làm sạch **ký tự tàng hình** (`\u200B`, `\uFEFF`) và chuyển đổi khoảng trắng cứng (`\u00A0` - NBSP) từ Word/PDF về khoảng trắng tiêu chuẩn.
  * Tuỳ chọn chuẩn hoá **dấu ngoặc kép thông minh (Smart Quotes)** và dấu gạch ngang từ iOS/macOS.

* **Đa phương thức nạp dữ liệu an toàn:**
  * **Chọn tập tin:** Hỗ trợ mọi định dạng văn bản (`.txt`, `.md`, `.json`, `.csv`, `.log`, `.html`...) với cơ chế giới hạn an toàn 5MB chống treo bộ nhớ.
  * **Dán từ Clipboard:** Dán nhanh 1-chạm kèm cơ chế bắt lỗi phân quyền thông minh.
  * **Kéo thả an toàn (Drag & Drop):** Hỗ trợ kéo thả cả tập tin lẫn khối văn bản bôi đen; tích hợp bộ chặn chống cướp trang khi kéo thả trượt ra ngoài.

* **Trực quan hoá & Thống kê toàn diện:**
  * Đánh dấu màu sắc trực quan: Màu đỏ gạch ngang cho nội dung bị xoá ở A, màu xanh lá cho nội dung được thêm mới ở B.
  * Hiển thị ký hiệu trực quan `↵` cho các dòng trống hoặc ký tự ngắt dòng bị thừa/thiếu.
  * Bảng thống kê chi tiết theo tiêu chuẩn Việt Nam: Tổng số ký tự, số từ, số dòng, số khối thay đổi (Diff Chunks) và số lượng phần tử biến đổi.

* **Tiện ích thao tác nhanh:**
  * **Hoán đổi A ⇄ B:** Đảo chiều hai văn bản ngay lập tức.
  * **Xoá tất cả:** Làm sạch nhanh toàn bộ vùng làm việc.
  * **Sao chép kết quả:** Xuất nhanh báo cáo tóm tắt đối chiếu vào bộ nhớ tạm.

* **Tối ưu hiệu năng (High Performance):**
  * Tích hợp bộ đệm **Debounce (200ms)** giúp gõ văn bản dài mượt mà không bị khựng giao diện.
  * Cơ chế phòng vệ ma trận giới hạn RAM, ngăn ngừa 100% nguy cơ tràn bộ nhớ và rò rỉ DOM.

---

## 🛠️ Hướng Dẫn Sử Dụng

### 1. Nạp dữ liệu vào ô A và B
* **Cách 1:** Nhập trực tiếp hoặc dán nội dung từ bàn phím.
* **Cách 2:** Bấm nút **Chọn tập tin** để tải file từ máy tính.
* **Cách 3:** Bấm nút **Dán** để nạp dữ liệu từ bộ nhớ tạm.
* **Cách 4:** Kéo và thả tập tin văn bản trực tiếp vào khung nhập liệu **A** hoặc **B**.

### 2. Thiết lập các tùy chọn đối chiếu
* **Phân biệt chữ hoa / chữ thường:** Bật nếu muốn phân biệt chính xác chữ hoa và chữ thường.
* **Cắt bỏ khoảng trống và dòng thừa ở đầu/cuối:** Loại bỏ các khoảng trắng vô nghĩa ở hai đầu văn bản.
* **Chuẩn hoá nhiều khoảng trắng liên tiếp:** Gộp các dấu cách thừa liền kề nhau thành 1 khoảng trắng duy nhất.
* **Chuẩn hoá dấu ngoặc kép & dấu gạch ngang:** Đồng bộ các dấu ngoặc uốn cong `“ ”` thành dấu ngoặc thẳng `"`.
* **Chế độ so sánh:** Chọn *So sánh theo cụm từ* (mặc định) hoặc *So sánh chi tiết từng ký tự*.

### 3. Xem kết quả & Xuất báo cáo
* Trạng thái đồng nhất (Hoàn toàn trùng khớp / Có sự khác biệt) và chi tiết sai lệch được hiển thị ngay bên dưới.
* Bấm nút **Sao chép kết quả** để lưu nội dung tóm tắt đối chiếu phục vụ cho công việc hoặc báo cáo.

---

## 📐 Quy Chuẩn Kỹ Thuật & Kiến Trúc

* **Kiến trúc:** Single-Page thuần trong 1 tập tin `.html` duy nhất, không phụ thuộc vào bất kỳ thư viện hoặc CDN bên ngoài (Zero Dependencies).
* **Bảng màu giao diện:** Chuẩn hoá 100% bằng CSS Variables theo bảng màu hệ thống cố định: `#0066B6`, `#4020D0`, `#009911`, `#EE6000`, `#FF2040`, `#000000`, `#1A1A1A`, `#CCCCCC`, `#FFFFFF`.
* **Đơn vị đo lường:** Viền dùng `px` nguyên bản (tối thiểu 2px), tất cả các kích thước còn lại dùng chuẩn `rem`.
* **Tương thích:** Chạy mượt mà trên tất cả các trình duyệt hiện đại (Chrome, Edge, Firefox, Safari) trên cả máy tính và thiết bị di động.

---

## 📝 Thông Tin Phát Triển

* **Tác giả:** Dương Tấn Chánh
* **Chuyên mục:** Ứng dụng web Single-Page Vanilla HTML/CSS/JS sạch