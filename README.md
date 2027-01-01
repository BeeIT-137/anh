# AI Image Studio

[Mở Image Studio](https://beeit-137.github.io/anh/)

Nhập API Key của bạn, nhập mô tả và bấm **Tạo ảnh ngay**. Để chỉnh sửa ảnh, chọn **Ảnh tham chiếu / Edit** rồi tải ảnh lên. Mặc định ứng dụng dùng `https://api.vilao.ai/v1` và model `anh`.

Trang GitHub Pages gửi yêu cầu trực tiếp từ trình duyệt tới API đã chọn. Chỉ dùng địa chỉ API bạn tin cậy. Trang không lưu khóa vào bộ nhớ trình duyệt sau khi tải lại. Chi phí tạo ảnh phụ thuộc vào nhà cung cấp API.

Khi có thay đổi trên nhánh `main`, GitHub Actions xuất bản `image-studio-portable.html` thành `index.html`. Không đưa khóa API vào mã nguồn hoặc quy trình triển khai.
