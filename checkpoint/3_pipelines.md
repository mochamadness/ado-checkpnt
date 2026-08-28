[DỄ]
Q1: Có những cách phổ biến nào để kích hoạt (chạy) một Pipeline trong Azure DevOps?
A1: Có 4 phương pháp chính:
- Manual (Chạy thủ công): Người dùng bấm nút "Run pipeline" trên giao diện.
- CI Trigger: Tự động chạy khi có code mới được Push hoặc Merge vào một nhánh (Branch).
- PR Trigger: Tự động chạy để test (Build Validation) khi Developer tạo Pull Request.
- Schedule: Hẹn giờ chạy tự động bằng cú pháp Cron (vd: Chạy nightly build mỗi đêm).

[DỄ]
Q2: Các khái niệm cơ bản cấu thành một Pipeline (YAML): Stage, Job, Step và Task có quan hệ như thế nào?
A2: Theo phân cấp từ lớn xuống nhỏ: 
- Pipeline chứa nhiều Stage (vd: Stage Build, Stage Deploy).
- Stage chứa nhiều Job (vd: Job chạy unit test, Job chạy build image).
- Job chứa nhiều Step (Mỗi step thực thi theo trình tự tuần tự).
- Một Task là khối chức năng nhỏ nhất, được đóng gói sẵn của một Step (ví dụ: Task tải file, Task chạy Bash script).

[DỄ]
Q3: Azure Pipelines có hai chế độ thiết kế là YAML và Classic UI. Sự khác biệt lớn nhất là gì và Microsoft khuyên dùng chế độ nào?
A3:
- Cổ điển (Classic UI): Kéo thả giao diện trực quan dể thiết lập build/release.
- YAML: Toàn bộ quy trình (cả build lẫn deploy) được viết dưới dạng mã code (Infrastructure as Code) trong file `.yml` và lưu trữ chung với Source Code.
Microsoft khuyên dùng YAML vì có thể version control, xem lại lịch sử thay đổi, review qua Pull Request, và đồng bộ dễ dàng giữa các nhánh (Branch).

[DỄ]
Q4: Bạn cần ít nhất một Agent để chạy Pipeline. Hiện tại Azure Pipelines hỗ trợ những loại Agent nào?
A4: Hệ thống Azure Pipelines cung cấp nhiều loại Agent với các mô hình quản lý và tính phí khác nhau:
1. **Microsoft-hosted agents**: Máy ảo (Linux, Windows, macOS) do chính Microsoft tạo ra và quản lý. Tự động bảo trì và nâng cấp.
2. **GitHub-hosted agents**: (Dành cho Azure DevOps Services) Cũng do Microsoft quản lý nhưng chạy trên hạ tầng GitHub, thanh toán theo mức xài pay-as-you-go.
3. **Self-hosted agents**: Máy chủ (server/VM) do tổ chức tự thiết lập và quản lý hoàn toàn môi trường (có sẵn trên cả Cloud và Server bản cài (on-prem).
4. **Managed DevOps Pools agents**: Dịch vụ quản lý toàn diện (fully managed). Hạ tầng VM/Container chứa agent chạy trên Azure subscription của Microsoft nhưng được cấu hình riêng cho team bạn.
5. **Azure Virtual Machine Scale Sets agents**: Một biến thể của self-hosted agent kết hợp sức mạnh tự động co giãn (autoscaled) của Cloud VM Scale Set, có thể tự động bật thêm máy chủ theo nhu cầu.

[DỄ]
Q5: Phân biệt sự khác nhau lớn nhất khi lựa chọn giữa Microsoft-hosted agent và Self-hosted agent. Khi nào thì nên dùng Self-hosted agent?
A5: 
- Microsoft-hosted agent: Mỗi lần chạy job là một môi trường rỗng, sạch (fresh state). Cực kì dễ sử dụng, không cần tốn chi phí và nhân sự bảo trì.
- Self-hosted agent: Do team tự quản lý (Có thể trên máy lokal, hoặc server nội bộ). 
- Dùng Self-hosted khi: Cần kết nối tới các tài nguyên nằm sâu trong mạng nội bộ (VPN, nội bộ Database on-premise), cần cài các tool có bản quyền riêng biệt mà Microsoft không hỗ trợ, hoặc cần hưởng lợi từ cơ chế cache tại chỗ (incremental build) để build project chục GB nhanh hơn.

[VỪA]
Q6: Variable Groups là gì? Tính bảo mật của Variable groups liên kết với Azure Key Vault như thế nào?
A5: Variable Groups (Nhóm biến) cho phép nhóm các biến lại để có thể gọi tái sử dụng trong nhiều pipeline khác nhau. Để bảo mật cao nhất, thay vì lưu bằng dạng text (dù có giấu pass), Variable Group có quyền trỏ thẳng sang Azure Key Vault. Lúc này, Azure Pipelines tự động get token qua một Service Connection để lôi config ra lúc thực thi; admin DevOps có thể xóa/đổi password ở Azure Vault mà không cần sửa pipeline.

[VỪA]
Q6: Service Connection là gì? Tại sao Azure Pipeline lại cần nó để tương tác với thế giới bên ngoài?
A6: Service Connection (Kết nối dịch vụ) là cơ chế an toàn lưu trữ các thông tin ủy quyền (credentials, token, SPN) để Azure Pipelines có quyền kết nối bảo mật tới các nền tảng của nhà cung cấp bên ngoài (ví dụ: Azure, AWS, Docker Hub, SonarQube). Nó tách biệt lớp cấu hình môi trường bên ngoài ra khỏi mã pipeline, che giấu mật khẩu khỏi kịch bản build/log.

[NÂNG CAO]
Q7: Pipeline Variables (Biến) là gì? Có những cú pháp gọi biến nào và câu lệnh để gán biến từ bên trong Script là gì?
A7: Variables cho phép lưu trữ và thay đổi giá trị linh hoạt trong các lần chạy pipeline.
- Có 3 cú pháp phân biệt thời điểm biên dịch:
  1. Macro syntax `$(var)`: Lấy giá trị ngay lúc runtime (khi Step bắt đầu chạy).
  2. Template expression `${{ var }}`: Lấy giá trị lúc Compile time (Trước khi pipeline bắt đầu chạy, thường dùng để chèn template hoặc điều kiện job).
  3. Runtime expression `$[var]`: Đánh giá logic/biến lúc chạy, thường dùng cho điều kiện (condition) hoặc gọi biến Output từ Job khác.
- Để set (gán) biến ngay bên trong đoạn script bash/powershell đang chạy, ta dùng Logging Command: `echo "##vso[task.setvariable variable=MyVar;isOutput=true;issecret=true]Giá_trị"` (Các properties hỗ trợ: `isOutput` để share cho job khác, `issecret` để làm mờ data thành ***).

[NÂNG CAO]
Q8: Phân biệt thuộc tính `dependsOn` và định nghĩa `condition` trong Pipeline YAML.
A8: 
- `dependsOn`: Dùng để ép buộc xử lý ràng buộc trật tự sắp xếp giữa các Job hoặc Stage. Job B có `dependsOn: JobA` nghĩa là Job B phải chờ Job A chạy xong mới chạy tiếp.
- `condition`: Dùng để giới hạn điều kiện logic thực thi (If-else). Bạn có thể viết `condition: failed()` hoặc `condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))` để ép Job B chỉ chạy nếu Job A lỗi hoặc có lệnh cụ thể. Bắt buộc kết hợp nếu không nó vẫn theo trình tự mặc định xử lý `succeeded` của tất cả stage trước đó.

[NÂNG CAO]
Q9: Làm thế nào để yêu cầu phải có người duyệt (Manual Approval) trước khi deploy lên môi trường Production nếu sử dụng Multi-stage YAML Pipeline?
A9: Không giống như chế độ Classic Release, với YAML Pipeline ta cần tính năng "Environments" của Azure Pipelines. 
1. Vào mục "Environments" ở Pipeline UI tạo một môi trường tên là "Production".
2. Cấu hình tính năng "Approvals and checks" trên environment đó và Add user (hoặc AD Group) thành người có quyền (Approver).
3. Trong file YAML, job dùng để deploy phải sử dụng keyword cấu trúc YAML `deployment: ` (không phải job thường) và trỏ thuộc tính `environment: Production`. Pipeline sẽ tự động tạm dừng (Pending) để chờ Approver (với notify mail) khi đi tới stage chạy lệnh deploy này.

[NÂNG CAO]
Q10: "Templates" trong YAML Pipeline là gì và tại sao chúng lại quan trọng khi xây dựng nền tảng (Platform Engineering) ở công ty?
A10: Templates (.yml tách rời) cho phép tái sử dụng (reuse) các khối logic (như bước build chuẩn, quét bảo mật, deploy) thay vì copy-paste code đi khắp nơi (DRY - Don't Repeat Yourself). Đối với quy mô bộ phận nền tảng, họ thường xây dựng Templates trung tâm chung cho tất cả các team khác tham chiếu đến; việc này giúp tiêu chuẩn hóa (standardize) quá trình CI/CD. Đảm bảo mọi microservice áp dụng cùng 1 bộ check bảo mật 1 cách bảo thủ, admin chỉ việc sửa ở 1 nơi.

---
### THỰC HÀNH TẠI CHỖ (HANDS-ON)

**Bài thực hành 1: Viết quy trình chạy đơn giản (CI)**
- **Nhiệm vụ:**
  1. Tạo 1 file `azure-pipelines.yml` trong Repo. Cấu hình chỉ Trigger khi code được commit vào nhánh `main`.
  2. Tạo 1 Stage "Build", chứa 1 Job, bên trong có 1 Step In ra màn hình thông báo bằng script Bash/PowerShell "Chao mung cac ban".
  3. Commit file vào source code và xem Azure Pipeline có nhận diện (Run) và xuất hiện ở giao diện Pipelines log ra đúng chữ đó không.
- **Mục tiêu test:** Nắm thành thạo cấu trúc căn bản YAML (Stage -> Job -> Step) và cách chạy trigger CI khi check-in mã nguồn.

**Bài thực hành 2: Áp dụng cơ chế kế thừa Variable & Secrets**
- **Nhiệm vụ:**
  1. Vào menu Library, tạo một Variable Group tên là "Config_Info". Thêm 1 biến dạng khóa bảo mật (Lock) tên là `DB_PASS` giá trị `Kiem_tra_Pass_bi_giau`.
  2. Cập nhật file Pipeline YAML để tham chiếu (include) tới Variable Group "Config_Info" bên trên.
  3. Bổ sung script cố tình log (echo) giá trị của `$(DB_PASS)` lên màn hình console. (Quan sát tính năng bảo mật: logs sẽ bị Mask trở thành các ký tự `***`  thay vì chữ Pass trong Pipeline log của ADO).
- **Mục tiêu test:** Đánh giá việc tạo nhóm biến chia sẻ và cách Azure DevOps mask/censor data bí mật để tránh lọt info lên pipeline log.

**Bài thực hành 3: Truyền Output Variable giữa các Job**
- **Nhiệm vụ:**
  1. Tạo 1 file `azure-pipelines.yml` nháp với 2 Job: `JobA` và `JobB`.
  2. Tại `JobA`, dùng Bash set một Output Variable thông qua Logging Command (`##vso...` set `isOutput=true`). Đừng quên cấu hình `name` cho step.
  3. Tại `JobB`, cấu hình `dependsOn: JobA`. Kéo (map) cái biến output đó xuống `JobB` thông qua khối `variables:` và in (`echo`) nó ra để chứng minh giá trị đã truyền thành công.
- **Mục tiêu test:** Đảm bảo ứng viên biết cách truyền dữ liệu (vd: truyền ID của Docker image mới tạo) từ phần build sang phần deploy mà không dùng môi trường Agent chung.

**Bài thực hành 4: Tạo quy trình kiểm duyệt (Approval & Environments) trước khi triển khai**
- **Nhiệm vụ:**
  1. Tạo một Environment trong hệ thống có tên là "Prod_Env".
  2. Tại Environment "Prod_Env", mở tính năng Approvals and checks -> thêm Group hoặc đích thân Appover Name của người dùng đó (Bạn hiện tại) là người cần phê duyệt.
  3. Cập nhật cấu hình Pipeline thiết lập tạo thêm 1 Stage "Deploy_To_Prod", và viết đoạn code kiểu thư viện sử dụng cú pháp Deployment Job (Trỏ target vào: `Prod_Env`).
  4. Chạy lại pipeline. Đảm bảo đến stage 2, Pipeline sẽ không tự chạy tiếp mà sẽ dừng chờ (Giao diện hiển thị nút Review/Approve xuất hiện), nhấn Approve và chờ nó thực thi xong.
- **Mục tiêu test:** Khả năng thiết lập bảo mật quy trình bằng Environments, Approval của Azure Pipeline Multi-Stage YAML (rất thường xuyên gặp khi cấp quyền lên Server thật).
