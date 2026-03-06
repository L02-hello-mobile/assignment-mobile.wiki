# 🔄 Luồng Người Dùng (User Flows)

Dưới đây là luồng tương tác chi tiết cho hai tính năng cốt lõi của ứng dụng: Thiết lập bản đồ và Quản lý nhiệm vụ dựa trên thông báo.

---

## 1. Luồng Ban Tổ Chức (BTC): Thiết lập bản đồ và Giao việc
**Mục tiêu:** Giúp BTC số hóa sơ đồ mặt bằng thủ công và phân bổ nhân sự vào các vị trí chiến lược.

| Bước | Hành động của BTC | Phản hồi của Hệ thống |
| :--- | :--- | :--- |
| **1** | Chọn "Tạo sự kiện mới" và nhập thông tin cơ bản. | Hiển thị màn hình thiết lập sự kiện. |
| **2** | Nhấn "Tải lên sơ đồ" và chọn ảnh mặt bằng từ máy điện thoại. | Tải ảnh lên Server và hiển thị ảnh toàn màn hình để bắt đầu ghim tọa độ. |
| **3** | **Chạm (Tap)** vào một vị trí cụ thể trên ảnh (VD: Cổng bảo vệ). | Hiển thị một Marker tạm thời tại điểm vừa chạm và mở Form nhập Task. |
| **4** | Nhập tên task, mô tả, chọn người phụ trách và đặt thời gian. | Hệ thống kiểm tra tính hợp lệ và gợi ý danh sách thành viên trong nhóm. |
| **5** | Nhấn "Xác nhận ghim". | Lưu tọa độ (x, y) theo % của ảnh. Marker chính thức xuất hiện trên bản đồ của tất cả thành viên. |
| **6** | Lặp lại thao tác cho các vị trí khác trên mặt bằng. | Cập nhật bản đồ sự kiện theo thời gian thực. |

---

## 2. Luồng Người Tham Gia: Nhận thông báo và Thực hiện nhiệm vụ
**Mục tiêu:** Đảm bảo nhân sự có mặt đúng nơi, đúng lúc và cập nhật tiến độ công việc tức thì.

| Bước | Hành động của Người tham gia | Phản hồi của Hệ thống |
| :--- | :--- | :--- |
| **1** | Đang ở màn hình khóa hoặc đang dùng ứng dụng khác. | (T-5 phút) Hệ thống gửi **Push Notification**: "Đã đến giờ nhiệm vụ [A] tại [Vị trí B]". |
| **2** | Chạm vào thông báo đẩy. | Ứng dụng tự động khởi động và chuyển thẳng vào tab Bản đồ sự kiện. |
| **3** | Quan sát bản đồ ảnh. | Camera tự động phóng to (Auto-focus) vào vị trí Marker đang nhấp nháy trên sơ đồ. |
| **4** | Chạm vào Marker để xem chi tiết yêu cầu công việc. | Hiển thị Popup thông tin: Nội dung cần làm, thời gian cần hoàn thành. |
| **5** | Sau khi thực hiện xong, chọn "Cập nhật trạng thái" -> "Hoàn thành". | Marker trên bản đồ đổi từ màu Đỏ sang màu Xanh. Gửi thông báo hoàn tất về máy BTC. |

---

## 3. Sơ đồ quy trình (Flowchart Mermaid)
*Dưới đây là sơ đồ trực quan biểu diễn luồng vận hành chính của hệ thống:*

```mermaid
graph TD
    A[BTC: Tạo sự kiện] --> B[Upload ảnh sơ đồ mặt bằng]
    B --> C[Chạm vào ảnh để thả Marker/Task]
    C --> D[Thành viên nhận Thông báo nhắc nhở]
    D --> E[Chạm thông báo: Tự động trỏ tới Marker trên Map]
    E --> F[Thành viên cập nhật trạng thái Task]
    F --> G{Đã xong?}
    G -- Chưa --> E
    G -- Rồi --> H[BTC theo dõi tiến độ tổng thể trên Map]