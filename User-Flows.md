# 🔄 Luồng Người Dùng Chi Tiết (Detailed User Flows)

Phần này mô tả luồng tương tác step-by-step của 5 tính năng cốt lõi (MVP) nhằm đảm bảo trải nghiệm người dùng liền mạch và giải quyết đúng bài toán điều phối nhân sự.

---

## 1. User Flow 1: Thiết lập bản đồ tùy chỉnh (Custom Map Overlay)
**Mục tiêu:** Cho phép Ban tổ chức (BTC) số hóa không gian sự kiện vật lý thành một bản đồ tương tác trên ứng dụng.
**Vai trò:** BTC

| Bước | Hành động của người dùng (BTC) | Phản hồi của hệ thống |
| :--- | :--- | :--- |
| **1** | Tại màn hình chi tiết Sự kiện, chọn tab "Bản đồ" (Map). | Hệ thống hiển thị trạng thái chưa có bản đồ, gợi ý nút "Tải lên sơ đồ". |
| **2** | Nhấn "Tải lên sơ đồ" và chọn ảnh (JPG/PNG) từ thư viện máy. | Hệ thống tải ảnh lên máy chủ, nén ảnh để tối ưu hiệu suất. |
| **3** | Xem trước ảnh và xác nhận. | Ảnh được render thành một không gian bản đồ (Map View) hỗ trợ thao tác zoom/pan. |
| **4** | Thử thao tác phóng to, thu nhỏ và kéo thả. | Giao diện phản hồi mượt mà, sẵn sàng cho việc thả Marker. |



---

## 2. User Flow 2: Quản lý Sự kiện & Thêm thành viên (Event & Team Management)
**Mục tiêu:** Tạo không gian làm việc chung và phân quyền cho những người liên quan.
**Vai trò:** BTC & Người tham gia

| Bước | Hành động | Phản hồi của hệ thống |
| :--- | :--- | :--- |
| **1** | **BTC:** Tại trang chủ, chọn "Tạo sự kiện" -> Nhập tên, thời gian, địa điểm. | Hệ thống khởi tạo sự kiện và tạo ra một Mã tham gia (Join Code) gồm 6 ký tự. |
| **2** | **BTC:** Chia sẻ Mã tham gia cho các thành viên đội event. | Hệ thống hiển thị danh sách chờ duyệt (nếu cài đặt chế độ riêng tư). |
| **3** | **Thành viên:** Tại trang chủ, chọn "Tham gia sự kiện" -> Nhập mã Code. | Hệ thống xác thực mã hợp lệ và thêm người dùng vào danh sách Member của sự kiện. |
| **4** | **Thành viên:** Truy cập vào không gian sự kiện vừa tham gia. | Hiển thị Dashboard sự kiện (Chưa có task nào được giao). |



---

## 3. User Flow 3: Giao việc trên bản đồ (Location-based Task Mapping)
**Mục tiêu:** Gắn một công việc cụ thể vào một vị trí vật lý trên sơ đồ.
**Vai trò:** BTC

| Bước | Hành động của người dùng (BTC) | Phản hồi của hệ thống |
| :--- | :--- | :--- |
| **1** | Mở tab "Bản đồ" của sự kiện. | Hiển thị sơ đồ mặt bằng đã tải lên ở User Flow 1. |
| **2** | **Chạm và giữ (Long press)** vào một vị trí cụ thể trên sơ đồ (VD: Khu vực sân khấu). | Xuất hiện một Marker tạm thời và Popup "Tạo công việc mới" bật lên. |
| **3** | Nhập: Tên công việc, Mô tả, Chọn người phụ trách từ danh sách thành viên, Đặt thời gian (Start/End time). | Form kiểm tra tính hợp lệ (Validate) của các trường dữ liệu. |
| **4** | Nhấn "Lưu lại". | Marker chính thức được ghim trên bản đồ. Dữ liệu (tọa độ %, thông tin task) được lưu vào Database. |



---

## 4. User Flow 4: Nhận thông báo đẩy (Smart Push Notification)
**Mục tiêu:** Đảm bảo thành viên không quên nhiệm vụ và biết chính xác vị trí cần đến.
**Vai trò:** Người tham gia

| Bước | Hành động của người dùng | Phản hồi của hệ thống |
| :--- | :--- | :--- |
| **1** | Đang sử dụng điện thoại bình thường (ở ngoài app). | Tới thời điểm **[Thời gian bắt đầu Task - 5 phút]**, Server gửi Push Notification. |
| **2** | Đọc thông báo: *"Nhiệm vụ: Setup âm thanh tại Sân khấu chuẩn bị bắt đầu!"*. | Thông báo hiển thị rõ Tên công việc và Địa điểm. |
| **3** | Chạm vào thanh thông báo. | App tự động mở (Deep Link), chuyển thẳng vào Sự kiện đó và mở tab Bản đồ. |
| **4** | Quan sát bản đồ. | Bản đồ tự động *focus* (tập trung) và *zoom* thẳng vào Marker của công việc đó (Marker đang nhấp nháy). |



---

## 5. User Flow 5: Theo dõi trạng thái & Lịch trình (Status Tracking & Schedule)
**Mục tiêu:** Giúp cá nhân quản lý công việc và BTC nắm bắt tiến độ sự kiện theo thời gian thực.
**Vai trò:** Người tham gia & BTC

| Bước | Hành động | Phản hồi của hệ thống |
| :--- | :--- | :--- |
| **1** | **Thành viên:** Mở tab "Việc của tôi" (My Tasks). | Hiển thị danh sách các task được giao, sắp xếp theo trình tự thời gian (Timeline). |
| **2** | **Thành viên:** Nhấn vào một task, chọn "Đổi trạng thái" -> "Đang làm" (In Progress). | Cập nhật Database. Marker của task này trên bản đồ đổi từ màu Xám sang màu Vàng. |
| **3** | **Thành viên:** Sau khi làm xong, đổi trạng thái thành "Hoàn thành" (Done). | Marker trên bản đồ chuyển sang màu Xanh lá. |
| **4** | **BTC:** Đứng ở tab Bản đồ nhìn tổng quan toàn bộ sơ đồ. | Thấy trực quan các Marker chuyển đổi màu sắc theo thời gian thực (Real-time update), nhận biết ngay khu vực nào đang trễ tiến độ (Màu đỏ). |



---

## 💡 Luồng tổng quan (Sơ đồ hệ thống)

```mermaid
graph TD
    A[BTC tạo Sự kiện & Upload ảnh sơ đồ] --> B[Thành viên nhập Code tham gia]
    B --> C[BTC gắn Marker & giao Task trên bản đồ ảnh]
    C --> D{Chờ đến T-5 phút}
    D -->|Kích hoạt| E[Gửi Push Notification tới Thành viên]
    E --> F[Thành viên bấm Notify -> Mở Map đúng vị trí Marker]
    F --> G[Thành viên làm xong -> Cập nhật trạng thái 'Done']
    G --> H[Hệ thống đổi màu Marker -> BTC thấy tiến độ 100%]