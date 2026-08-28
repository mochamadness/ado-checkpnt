[DỄ]
Q1: Tổ chức cấp bậc (Hierarchy) cơ bản trong Azure DevOps là gì? Phân biệt Organization và Project.
A1: Cấu trúc là Organization -> Project. 
- Organization (Org) đại diện cho công ty hoặc tài khoản của bạn, là mức quản lý cao nhất, thường liên kết với billing (thanh toán). 
- Project dự án đại diện cho các nhóm hoặc sản phẩm khác nhau. Một Org có thể chứa hàng trăm Project. Mọi dữ liệu (Boards, Repos, Pipelines) đều nằm bên trong lớp Project.

[DỄ]
Q2: Khái niệm "Access Levels" (Basic, Stakeholder, Visual Studio Subscriber) ảnh hưởng gì đến user?
A2: Truy cập phân quyền cấp Organization để cấp license.
- Stakeholder: Thường là free, chỉ có quyền vào tạo/sửa lỗi cho Boards (không có quyền nhìn thấy Repo code hay Pipeline CI). Dành cho Khách hàng QA, tester hoặc PM.
- Basic: Đầy đủ quyền xài cơ bản, thường limit khoảng 5 user free đầu tiên, dành cho Developers.

[DỄ]
Q3: Azure Active Directory (Microsoft Entra ID) có liên quan gì đến Azure DevOps?
A3: Để quản lý nhân sự quy mô lớn, các công ty nối (connect) Azure DevOps Organization vào Microsoft Entra ID. Việc này giúp login an toàn bằng email công ty, ép buộc xác thực 2 lớp (MFA), và quan trọng nhất: khi nhân viên nghỉ việc chỉ cần vô hiệu hóa tài khoản AD lập tức hệ thống Azure DevOps tự động chặn truy cập mà không tốn công quản lý lẻ từng Org.

[VỪA]
Q4: Personal Access Token (PAT) là gì? Nó thường được dùng trong trường hợp nào và làm sao để đảm bảo bảo mật với PAT?
A4: PAT là một đoạn token mã hóa dùng để thay thế mật khẩu thật khi gọi các API của Azure DevOps hoặc khi các công cụ command-line/git thứ 3 muốn push code. Khi tạo PAT để an toàn: nên set hạn (expiration date) ngắn, và đặc biệt áp dụng "Least Privilege" - chỉ check chọn các Scope cần thiết (ví dụ: chỉ chọn quyền Read_Repo thay vì chọn Full Access).

[VỪA]
Q5: Có nên add trực tiếp một email User user@company.com vào cài đặt phân quyền của Repository để cấm họ đọc không? Cách chuẩn nhất (Best Practice) là gì?
A5: Tuyệt đối KHÔNG nên thiết lập (Assign) quyền cho từng cá nhân nhỏ lẻ. Quy chuẩn là:
1. Tạo một Azure DevOps Group (ví dụ: "Freelancer_Group").
2. Đưa email của User vào Group đó.
3. Thiết lập quyền cấm đọc (Deny) trên Repo cho toàn bộ nhóm "Freelancer_Group". Điều này đảm bảo về sau có thêm nhân sự mới vào đội freelancer, admin chỉ nhét người đó vào Group là xong.

[VỪA]
Q6: Project Administrators Group có quyền sinh sát cao nhất ở Project. Nhưng liệu thao tác vô tình xóa Project có khôi phục lại được không? Xóa Organization thì sao?
A6: Xóa Project là "Soft delete", dữ liệu sẽ vẫn được lưu trong bộ nhớ tạm của Organization tối đa **28 ngày**. Trong 28 ngày đó Project Admin có thể Restore lại y như cũ. Rủi ro nặng nhất là Xóa Organization thì không thể Undo dễ dàng mà phụ thuộc nhiều vào support ticket của Microsoft.

[NÂNG CAO]
Q7: Permission Inheritance (Kế thừa quyền) hoạt động như thế nào trong Azure DevOps? Giả sử tôi cấu hình Project: "Intern Group" có quyền Read = Allow, nhưng ở Repo X cụ thể tôi lại set "Intern Group" có Read = Deny. Kịch bản nào xảy ra?
A7: Trong cơ chế phân quyền, ADO xử lý: State "Deny" sẽ mạnh hơn và override đè lên mọi "Allow". Nhóm Intern này vẫn vào được project bình thường xem các repo, nhưng họ hoàn toàn không nhìn thấy sự tồn tại của bảng Repo X.

[NÂNG CAO]
Q8: Nếu một user vừa thuộc Group A (được set Allow) vừa thuộc Group B (được set Deny) và 2 nhóm này giao tranh trên cùng 1 nguồn tài nguyên thì kết quả cuối cùng là user đó Allow hay Deny?
A8: Phép phủ định tối cao. Khi xảy ra xung đột quyền giữa các nhóm chứa cùng user, trạng thái "Deny" luôn thắng "Allow". User đó sẽ KHÔNG được truy cập tài nguyên đó.

[NÂNG CAO]
Q9: Organization Settings có tính năng "Security Policies" - Third-party application access (OAuth). OAuth có gì khác với việc Developer đang dùng PAT?
A9: PAT do cá nhân developer chủ động bấm tạo và dán cấu hình cho máy móc tự kỷ (Script). Trong khi đó, tính năng ứng dụng của bên thứ 3 (OAuth) thường là khi bạn xài web/phần mềm có nút "Sign In With Azure DevOps" và web đó bật xin quyền vào Repo của bạn (giống Facebook / Google login). Là Admin tổ chức, bạn đôi khi sẽ phải tắt cơ chế này để cấm nhân sự tự ý liên kết account ADO của công ty với các tool rác trên internet.

[NÂNG CAO]
Q10: Audit Log (Nhật ký kiểm toán) trong Azure DevOps được dùng để làm gì?
A10: Tính năng quan trọng được đòi hỏi ở Enterprise. Audit Log ghi lại hầu hết 100% các sự kiện làm THAY ĐỔI CẤU HÌNH (như: Ai vừa xoá nhánh, ai vừa thay đổi policy, ai vừa Add thêm người ngoài, ai cấp quyền Admin). Nhưng lưu ý: Nó không log những truy vấn thay đổi data nhỏ lẻ dạng Git push code hay Board update, chủ yếu nhắm tới các truy vết security/policy cấp cao. Admin xem được 90 ngày.

[NÂNG CAO]
Q11: Dưới vai trò là người quản lý tài chính tổ chức (Billing). Bạn nhận thấy tiền CI/CD tháng này bị đội lên, nguyên nhân phổ biến là gì? Parallel Job là gì?
A11: Số lượng người dùng xài (sau mức Basic Free) và số phút xài của Microsoft-hosted Agent là các nguồn tốn phí. Chi phí lớn thường đến từ "Parallel Job" = Khả năng chạy ĐỒNG THỜI nhiều CI Pipeline. Mặc định tổ chức free 1 parallel job. Để DevOps có thể chạy 1 cụm 5 pipelines đồng thời cùng 1 giây để team không chờ nghẽn cổ chai (queue), bạn phải mua vĩnh viễn thêm 4 lô "Parallel Job" ở Organization Settings.

[NÂNG CAO]
Q12: Service Connections Role trong Project Settings chia làm User, Creator và Administrator. Chúng khác biệt như thế nào?
A12: Service Connection đóng vai trò nắm giữ thông tin nhạy cảm.
- User Role: Pipeline chạy tự động hoặc dev chạy pipeline ĐƯỢC PHÉP tiêu thụ và sử dụng kết nối service đấy nhưng không nhìn thấy được mật khẩu thô bên trong.
- Creator Role: User có quyền được tạo thêm 1 kết nối API/secret mới đẩy cho project xài.
- Administrator Role: Quyềntối thượng, bạn có vào để edit cấu hình Service Connection, xóa nó và cấp quyền cho User khác xài nó.

---
### THỰC HÀNH TẠI CHỖ (HANDS-ON)

**Bài thực hành: Khảo sát quy chuẩn phân quyền cơ bản (Security Best Practice)**
- **Nhiệm vụ:**
  1. Yêu cầu ứng viên đi vào Project Settings -> Teams -> Tạo một team mới tên "Read_Only_Audit_Team".
  2. Tại cấp Project permissions, hãy chỉ định Audit Team này không có quyền tạo branch (Create Branch = Deny).
  3. Ở riêng cái Repository được chỉ định ("Core-Architecture-Repo"), chỉnh Audit Team thành (Mọi quyền Contribute, Push code, Branch = Deny).
  4. Đăng nhập hoặc Invite một email ẩn danh vào Audit team và giả lập test họ truy cập vào Repo đó coi có bị khóa giao diện không?
- **Mục tiêu test:** Đo cách phản xạ và tìm đường đi (Navigation) đến đúng Menu Team vs Security của Project/Repos của người mới. Test việc tuân thủ quy tắc Group-based (tạo Group thay vì đi gán mail cá nhân).
