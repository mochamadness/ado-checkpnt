# Các khái niệm cơ bản về DevOps

[DỄ]
Q1: DevOps là gì? Nó có phải là một chức danh hay một tools không?
A1: DevOps không đơn thuần là một tool hay một chức danh, mà là sự kết hợp của Văn hóa (Culture), Các phương pháp/quy trình (Practices), và Công cụ (Tools). Nó nhằm phá bỏ bức tường ngăn cách giữa đội ngũ Phát triển phần mềm (Development) và đội ngũ Vận hành (Operations), giúp đưa sản phẩm đến tay người dùng nhanh và an toàn hơn.

[DỄ]
Q2: CI/CD là viết tắt của từ gì? Ý nghĩa của từng phần là gì?
A2: CI/CD là Continuous Integration (Tích hợp liên tục) và Continuous Delivery/Deployment (Phân phối/Triển khai liên tục).
- CI: Các developer thường xuyên hợp nhất (merge) code vào một nhánh chung. Mỗi lần merge đều được tự động build và chạy test để phát hiện lỗi sớm.
- CD (Delivery): Đảm bảo mã nguồn luôn ở trạng thái sẵn sàng để deploy lên môi trường Production bất kỳ lúc nào (nhưng có thể cần người bấm nút duyệt).
- CD (Deployment): Tự động deploy thẳng lên Production sau khi pass qua mọi test mà không cần sự can thiệp của con người.

[VỪA]
Q3: Tại sao doanh nghiệp và các dự án lại cần áp dụng DevOps? Lợi ích lớn nhất là gì?
A3: 
1. Tăng tốc độ phát hành tính năng mới ra thị trường (Time to market).
2. Tăng chất lượng phần mềm, giảm thiểu rủi ro (lỗi được phát hiện ngay từ khâu CI).
3. Đóng gói và chuẩn hóa quy trình, loại bỏ các tác vụ thủ công dễ sai sót (Manual errors).
4. Phản hồi nhanh (Fast feedback loop) từ khách hàng để định hướng phát triển.

[VỪA]
Q4: Vòng đời DevOps (DevOps Lifecycle) bao gồm những giai đoạn cốt lõi nào?
A4: Thường bao gồm một vòng lặp liên tục (hình số 8 - biểu tượng vô cực): Plan (Lên kế hoạch) -> Code (Viết code) -> Build (Biên dịch) -> Test (Kiểm thử) -> Release (Đóng gói) -> Deploy (Triển khai) -> Operate (Vận hành) -> Monitor (Giám sát) -> lại quay về Plan.

[NÂNG CAO]
Q5: Infrastructure as Code (IaC) là gì? Khái niệm này đóng vai trò gì trong DevOps?
A5: IaC là việc quản lý và cung cấp hạ tầng máy chủ (Server, Network, Database...) thông qua code thay vì cấu hình thủ công qua giao diện. (Ví dụ dùng Terraform, ARM Templates, Bicep). Qua đó, hạ tầng cũng có thể được version control (lưu trên Git), review code như phần mềm và triển khai tự động nhất quán cho nhiều môi trường (Dev, QA, Prod), tránh hiện tượng "môi trường này chạy được nhưng môi trường kia thì lỗi".
