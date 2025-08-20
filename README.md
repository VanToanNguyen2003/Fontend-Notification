# Dự Án FE – Hệ Thống Gửi Thông Tin Giáo Vụ

> Frontend cho hệ thống quản lý & gửi thông báo đa nền tảng trong trường đại học. Kết nối với BE Spring Boot, hỗ trợ realtime (WebSocket + FCM), đăng nhập JWT, phân quyền theo vai trò và nhập/xuất dữ liệu qua BE.

---

## 🎯 Mục tiêu

* Cung cấp màn hình quản trị và người dùng để **gửi/nhận thông báo** theo phạm vi linh hoạt (toàn trường, khoa, niên khóa, nhóm học tập, cá nhân).
* **Realtime**: cập nhật thông báo tức thời qua **WebSocket** và **Firebase Cloud Messaging (FCM)**.
* **Bảo mật**: Đăng nhập/ủy quyền bằng **JWT**, phân quyền theo **Admin / CBNV / Giảng viên / Sinh viên**.
* **Trải nghiệm**: giao diện hiện đại, phản hồi nhanh, hỗ trợ tìm kiếm – lọc – phân trang.

---

## 🧩 Công nghệ sử dụng

* **React (Vite) **
* **Tailwind CSS** + **Ant Design**
* **React Router**
* **Axios** (interceptors JWT)
* **Socket/WebSocket client** (STOMP/SockJS)
* **Firebase Web** (FCM cho web push)

---

## 🧭 Điều hướng chính (UI)

* **Đăng nhập** (JWT) / Quên mật khẩu (qua BE nếu có)
* **Dashboard**: số thông báo hôm nay, biểu đồ, tỉ lệ đọc
* **Thông báo**: danh sách, lọc/phân trang, tạo/sửa/xem, upload file, chọn phạm vi (toàn trường/khoa/niên khóa/nhóm/cá nhân), tùy chọn gửi mail
* **Nhóm học tập**: danh sách nhóm, chat realtime, thông báo trong nhóm
* **Danh mục**: sinh viên, giảng viên, lớp học, môn học, khoa, niên khóa, học kỳ, tài khoản
* **Thống kê/Báo cáo**
* **Hồ sơ cá nhân**: cài đặt thông báo, đổi mật khẩu

---

## 🔗 Tương thích Backend

* BE: `Java 17+, Spring Boot, Spring Security, Spring Data JPA, MySQL, Swagger, JWT, FCM, WebSocket`.
* FE đọc **Swagger** của BE để sinh types (có thể dùng `openapi-typescript` để tạo DTO tự động).

---

## ⚠️ Bản quyền

* Đây là sản phẩm sáng tạo của nhóm. **Không sao chép** dưới mọi hình thức khi chưa có sự cho phép của tác giả.
