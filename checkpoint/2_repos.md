[DỄ]
Q1: Azure Repos hỗ trợ những loại Version Control nào? Phân biệt chúng một cách ngắn gọn.
A1: Hỗ trợ Git và TFVC (Team Foundation Version Control). Git là hệ thống phân tán (Distributed VC) - mỗi người đều có local copy của toàn bộ lịch sử. TFVC là hệ thống tập trung (Centralized VC) - dữ liệu lịch sử nằm trên server và tải từng file về.

[DỄ]
Q2: Khái niệm Pull Request (PR) là gì và tại sao nó lại quan trọng trong làm việc nhóm?
A2: Pull Request là một yêu cầu hợp nhất (merge) code từ nhánh này (ví dụ: feature) sang nhánh khác (ví dụ: main). Nó quan trọng vì nó tạo ra một bước đệm để các thành viên khác trong team xem xét đoạn code đó (Code Review) thảo luận, phát hiện lỗi hoặc sai chuẩn coding trước khi đoạn code đó thực sự ảnh hưởng đến nhánh chính.

[VỪA]
Q3: Sự khác biệt giữa Fork và Branch trong Git là gì?
A3: 
- Branch: Tạo một hướng đi mới tách ra từ mã nguồn hiện tại nhưng vẫn nằm trong CÙNG một Repository. Dùng khi cả team có quyền ghi cùng kho code và phát triển các tính năng khác nhau.
- Fork: Tạo một bản sao độc lập của TOÀN BỘ Repository sang một nơi khác (thường là project hoặc tài khoản cá nhân khác). Dùng khi đóng góp mã nguồn mở (Open Source) hoặc team không có quyền ghi chép trực tiếp vào repository gốc.

[VỪA]
Q4: Branch Policies là gì? Nêu 3 policy phổ biến nhất nên cấu hình cho nhánh `main` (hoặc `master`).
A4: Branch Policies là các quy tắc được cấu hình trên một nhánh để bảo vệ nhánh đó (ngăn đẩy code trực tiếp, bắt buộc thông qua Pull Request). 3 policy phổ biến:
1. Đòi hỏi ít nhất 1-2 người review (Require a minimum number of reviewers)
2. Bắt buộc PR phải liên kết với Work Items (Check for linked work items)
3. Build Validation (chạy thành công một pipeline tự động để đảm bảo code compile được và pass test trước khi merge).

[NÂNG CAO]
Q5: Trong cấu hình Branch Policies, tính năng "Auto-complete" của một Pull Request hoạt động như thế nào?
A5: Khi developer nhấn nút "Auto-complete", PR sẽ không merge ngay lập tức mà hệ thống đưa PR vào trạng thái chờ (Wait). Nó tiếp tục chờ cho đến khi TẤT CẢ các conditions (policies) đều được thỏa mãn (ví dụ: chờ build CI chạy xong (mất khoảng 10-15 phút), chờ người review cuối cùng Approve). Ngay khi đủ điều kiện, Azure DevOps sẽ tự động hoàn tất merge mã nguồn mà không cần ai phải quay lại bấm merge thủ công.

[NÂNG CAO]
Q6: Khi hoàn thành một Pull Request, người dùng có các tùy chọn merge type nào? Phân biệt "Merge (no fast-forward)" và "Squash merge". Khi nào nên dùng Squash merge?
A6: Các loại: Merge, Squash merge, Rebase, và Semi-linear merge.
- Merge (no fast-forward): Giữ lại tất cả các commit nhỏ của nhánh feature và tạo ra thêm 1 commit merge để nối vào lịch sử nhánh chính. Lịch sử nhánh chính sẽ rất chi tiết nhưng dễ bị rối.
- Squash merge: Gộp (kẹp) tất cả các commit của nhánh feature thành 1 commit duy nhất rồi đưa vào nhánh chính.
- Nên dùng Squash merge khi nhánh feature có quá nhiều commit rác nhỏ lẻ (ví dụ: "fix typo", "update again"), giúp nhánh chính sạch sẽ và dễ dàng revert nguyên cụm tính năng đó nếu cần.

[NÂNG CAO]
Q7: Cherry-pick PR trong Azure Repos được sử dụng trong trường hợp nào?
A7: Tính năng Cherry-pick dùng để copy chuẩn xác các commits (hoặc toàn bộ thay đổi của một Pull Request đã hoàn thành) từ nhánh này mang qua áp dụng trên một nhánh khác. Ví dụ điển hình là "Backporting": ta vừa vá một Bug X nghiêm trọng trên nhánh `main`, và muốn mang y hệt bản vá đó ráp ngược lại vào nhánh cài đặt khách hàng cũ là `Release/v1.0` mà không mang theo các tính năng mới của nhánh `main`.

---
### THỰC HÀNH TẠI CHỖ (HANDS-ON)

**Bài thực hành 1: Khởi tạo, bảo vệ và đóng góp code (Branching & PR)**
- **Nhiệm vụ:**
  1. Tạo một Repository mới. Bật Branch Policies cho nhánh `main` với điều kiện: Bắt buộc tối thiểu 1 người Review và bắt buộc phải liên kết Work Item.
  2. Tại máy local hoặc dùng web interface, tạo một nhánh mới `feature/login` từ nhánh `main`.
  3. Thêm một file `README.md` mới, commit và push nhánh đó lên server.
  4. Tạo Pull Request từ nhánh `feature/login` vào `main`. (Thử xem có thể tự merge ngay được không nếu không thỏa điều kiện policy).
- **Mục tiêu test:** Đảm bảo ứng viên biết cách bảo vệ nhánh (Branch Policies) và chu trình căn bản của Git (Branch -> Commit -> Push -> PR). 

**Bài thực hành 2: Cấu hình Build Validation và xử lý Merge Conflict cơ bản**
- **Nhiệm vụ:**
  1. Yêu cầu 2 người (hoặc tự tạo 2 nhánh khác nhau từ nhánh `main`) cùng chỉnh sửa vào cùng một dòng trên cùng 1 file. Đầu tiên 1 nhánh merge vào `main` trước.
  2. Tạo PR cho nhánh còn lại. Hệ thống sẽ báo "Merge Conflict". Nhiệm vụ là phải resolve ngay trên giao diện web của Azure DevOps (công cụ resolve của browser) hoặc kéo về máy để resolve.
- **Mục tiêu test:** Hiểu bản chất xung đột code (Conflict), cách giải quyết Conflict dựa trên công cụ Azure Repos.
