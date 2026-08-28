[DẼ]
Q1: Work Item trong Azure Boards là gì? Kể tên một số loại Work Item phổ biến.
A1: Work Item là công cụ để theo dõi các công việc, lỗi, tính năng, hoặc yêu cầu. Các loại phổ biến (tùy theo process) bao gồm: Epic, Feature, User Story, Product Backlog Item (PBI), Task, Bug.

[VỪA]
Q2: Làm thế nào để tự động liên kết (link) một Commit hoặc một Pull Request (PR) với một Work Item trong quá trình làm việc?
A2: Developer có thể gõ "#[ID_Của_Work_Item]" vào message của commit hoặc trong description của Pull Request. Hoặc có thể add trực tiếp từ giao diện của PR. Có thể dùng cú pháp "Fixes #[ID]" để tự động chuyển state của work item sang Done/Resolved khi PR được merge.

[NÂNG CAO]
Q3: Sự khác biệt cơ bản giữa các Process Templates (Scrum, Agile, CMMI, Basic) là gì? Nếu dự án đang chạy Scrum mà muốn thêm một trạng thái (state) mới cho Task thì làm thế nào?
A3: Khác biệt ở cách gọi tên và cấu trúc phân cấp Work Item (ví dụ: Agile dùng User Story, Scrum dùng PBI). Để thêm State mới, Azure DevOps không cho phép sửa trực tiếp các process mặc định, ta phải tạo một "Inherited Process" (kế thừa từ Process gốc), sau đó thêm State mới vào Inherited Process đó, và chuyển cấu hình của Project sang sử dụng Process mới.

[DỄ]
Q4: Area Path và Iteration Path khác nhau thế nào trong Azure Boards?
A4: Area Path dùng để phân chia theo cấu trúc sản phẩm/kiến trúc logic (ví dụ: Team Web, Team Mobile, Backend module). Iteration Path dùng để phân chia theo thời gian (ví dụ: Sprint 1, Sprint 2, Release 1.0).

[VỪA]
Q5: Tính năng Queries trong Azure Boards rất mạnh mẽ. Làm sao để tạo ra một Query luôn luôn hiển thị các "Active Bugs" được gán cho chính người đang xem (mỗi người dùng mở ra sẽ thấy bug của riêng họ)?
A5: Khi cấu hình điều kiện Query, ở cột Value của trường "Assigned To", ta sử dụng biến `@Me`. Và thiết lập thêm các điều kiện "Work Item Type" = "Bug", "State" = "Active".

[VỪA]
Q6: Quy tắc (Rules) đối với Work Item là gì? Ví dụ khi một Bug chuyển sang trạng thái "Resolved", làm sao bắt buộc developer phải điền thông tin vào một trường tự định nghĩa tên là "Root Cause"?
A6: Ta thiết lập Rules ở phần cài đặt Process (giao diện cấu hình Inherited Process). Tạo một rule với điều kiện (Conditions): "When a work item state changes to... Resolved" và gán hành động (Actions): "Make required... Root Cause". Nếu không điền, hệ thống sẽ không cho Save.

[NÂNG CAO]
Q7: Delivery Plans trong Azure Boards giải quyết bài toán gì?
A7: Delivery Plans cung cấp một góc nhìn tổng thể dạng lịch trình (timeline/Gantt chart) đối với các work items (thường là cấp bậc Epic/Feature). Điểm nổi bật nhất là nó cho phép theo dõi kế hoạch của NHIỀU team khác nhau, thuộc NHIỀU project khác nhau trên cùng một màn hình để phát hiện sự phụ thuộc chéo (dependencies) và đồng bộ lịch ra mắt sản phẩm.

[NÂNG CAO]
Q8: Khi nào nên sử dụng Tags (Gắn thẻ) và khi nào nên tạo thêm Custom Field (Trường tùy chỉnh) cho Work Item?
A8: Dùng Tags khi bạn cần phân loại nhanh, ghi chú linh hoạt tạm thời cho từng trường hợp đặc biệt (ai cũng có thể gõ tag mới). Dùng Custom Field khi dữ liệu mang tính cấu trúc cố định, thiết lập được danh sách chọn trước (Dropdown), phục vụ tốt cho report trên Dashboard liên tục, ổn định và có thể ép buộc người dùng phải điền thông qua Rules.

---
### THỰC HÀNH TẠI CHỖ (HANDS-ON)

**Bài thực hành 1: Quản lý Backlog và Cấu trúc Work Item**
- **Nhiệm vụ:**
  1. Mở project sandbox, tạo 1 Epic tên là "Xây dựng hệ thống Thanh Toán".
  2. Bên trong Epic đó, phân rã (tạo child) thành 2 Feature: "Tích hợp ví điện tử" và "Xử lý hoàn tiền".
  3. Trong Feature "Tích hợp ví điện tử", tạo 2 User Story (hoặc PBI): "API kết nối Momo" và "Giao diện chọn ví".
  4. Gán (Assign) "API kết nối Momo" cho chính mình, set thuộc tính Area Path thành một node con bất kỳ và Iteration Path là Sprint hiện tại.
- **Mục tiêu test:** Đánh giá khả năng thao tác giao diện Boards, hiểu rõ phân cấp Parent-Child và biết cách gán Area/Iteration.

**Bài thực hành 2: Customization (Query & Inherited Process)**
- **Nhiệm vụ:**
  1. Tạo một Custom Query tên "My Active Tasks" với điều kiện: Phân công cho tôi (`@Me`), trạng thái là "`Active`/`In Progress`/`Todo`", loại Work Item là "Task" hoặc "Bug".
  2. Ghim (Pin) Query này dưới dạng một biểu đồ tròn (Pie chart) lên Dashboard của dự án.
  3. Truy cập Org Settings, tạo một Inherited Process (kế thừa từ Process hiện hữu). Thêm một Custom Field "Cause" dạng Dropdown (Code, Data, Config) vào một Bug work item type.
  4. Tạo một Rule: Khi chuyển Bug sang "Resolved", trường "Cause" bắt buộc (Required) phải được chọn.
- **Mục tiêu test:** Kiểm tra kỹ năng xử lý hệ thống Query/Dashboard và quan trọng nhất là năng lực tùy biến quy trình (Process Customization) cốt lõi của Admin Boards.
