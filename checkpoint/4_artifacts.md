[DỄ]
Q1: Azure Artifacts được sử dụng để làm gì? Kể tên một số loại package nó hỗ trợ?
A1: Azure Artifacts đóng vai trò là một kho chứa (Registry) nội bộ dùng để lưu trữ và quản lý các package chia sẻ (library) dùng chung trong dự án/công ty. Nó hỗ trợ các loại package như: NuGet (.NET), npm (Node.js), Maven (Java), Python (pip), và Universal Packages.

[DỄ]
Q2: "Feed" trong Azure Artifacts là gì? Bạn có thể kiểm soát quyền truy cập của một Feed không?
A2: Feed là một kho lưu trữ logic (container) gom nhóm các package lại với nhau. Bạn có thể tạo nhiều Feed trong một Project, hoặc ở cấp độ Organization. Bạn hoàn toàn có thể phân quyền (Reader, Contributor, Owner) cho từng Feed để chỉ định xem team nào hay pipeline nào được phép tải hoặc push package.

[VỪA]
Q3: Phân biệt các cấp độ Permission chính (Reader, Contributor, Collaborator, Owner) trong một Feed của Azure Artifacts.
A3: 
- Reader: Chỉ được phép tải (download/restore) các packages về dùng. (Thường gán cho Pipeline chạy build hoặc toàn bộ Developer).
- Collaborator: Được phép tải, và được phép lưu package từ Upstream Sources vào Feed, nhưng KHÔNG được Publish version mới của package nội bộ.
- Contributor: Được phép Publish package mới (nhưng không thể ghi đè/xóa một version đã publish do tính chất bất biến "immutability").
- Owner: Quyền tối cao, có thể tạo Feed, xóa Feed, đổi quyền cho người khác, và quản lý Retention policies.

[VỪA]
Q4: Khái niệm "Package Immutability" (Tính bất biến) trong Azure Artifacts là gì? Tại sao nó ảnh hưởng đến quyền Contributor?
A4: Tính bất biến nghĩa là khi bạn đã publish một package phiên bản `v1.0.0` lên Feed, bạn KHÔNG THỂ sửa code và publish lại đè lên chính cục `v1.0.0` đó lần nữa. Kể cả có là Owner hay Contributor. Nếu code lỗi, bắt buộc phải tăng version lên `v1.0.1`. Điều này đảm bảo tính vẹn toàn, tránh việc app đang tải `v1.0.0` chạy bình thường hôm nay, ngày mai tải lại `v1.0.0` tự dưng bị sập do cấu trúc bên trong thay đổi âm thầm.

[VỪA]
Q5: Sự khác biệt cốt lõi giữa Pipeline Artifacts (Publish Pipeline Artifact) và Azure Artifacts là gì?
A5: 
- Pipeline Artifacts: Dùng để truyền các file dữ liệu tạm thời (ví dụ: file zip code vừa build xong) từ Job/Stage này sang Job/Stage khác trong CÙNG MỘT lần chạy của pipeline. Nó có tuổi thọ bằng với lần chạy pipeline đó và tự động bị xóa đi.
- Azure Artifacts: Dùng để lưu trữ các gói thư viện phiên bản hóa (NuGet, npm) dài hạn có thể chia sẻ cho TẤT CẢ các pipeline và repository khác sử dụng lại như một dependency.

[VỪA]
Q6: Một Package (hay một Feed) có thể được sử dụng chéo (chia sẻ) giữa các Project khác nhau, hoặc giữa các Organization khác nhau không?
A6: 
- **Giữa các Project (Cùng 1 Org): CÓ.** Bạn có thể tạo Feed ở cấp độ Organization (Organization-scoped feed), lúc này mọi Project trong Org đó đều nhìn thấy và xài chung file đè lên nhau được. (Cần tinh chỉnh quyền cấp Project Collection Build Service để CI/CD truy cập).
- **Giữa các Organization khác nhau: KHÔNG THỂ trực tiếp.** Azure Artifacts không hỗ trợ chia sẻ thẳng 1 Feed cho 2 Organization khác nhau. Tổ chức nào xài Feed tổ chức nấy. Nếu bạn muốn share, bạn phải add Org thứ 2 đó làm "Upstream Source" của Org thứ 1 (Mô hình này không phổ biến và khó setup xác thực) hoặc public hẳn cái cục package đó ra open_source public feed như npmjs.

[VỪA]
Q7: "Upstream Sources" trong một Feed của Azure Artifacts là gì và nó giúp ích như thế nào?
A7: Upstream Sources cho phép kết nối Feed nội bộ của dự án với các kho Public (như npmjs.com, nuget.org). Khi developer tải một package public, feed nội bộ sẽ tự động giữ lại (cache) bản sao của package đó. Điều này giúp bảo vệ team khi server public bị sập hoặc tác giả xóa package, đảm bảo build pipeline luôn ổn định.

[NÂNG CAO]
Q8: "Feed Views" (như `@Local`, `@Prerelease`, `@Release`) có tác dụng gì?
A8: Feed Views giúp dán nhãn hoặc đánh dấu chất lượng của từng phiên bản package mà không cần tạo nhiều Feed rác. Ví dụ, pipeline C đẩy bản test lên `@Prerelease`. Khi team QC test pass, gói đó được tự động thăng cấp (promote) lên `@Release`. Các dự án khác chỉ "trust" và lấy các gói ở view `@Release` để sử dụng.

[NÂNG CAO]
Q9: "Universal Packages" trong Azure Artifacts có nghĩa là gì? Tại sao phải dùng nó?
A9: NuGet hay Npm chỉ hỗ trợ các format riêng hẹp cho .NET và JS. Trong khi đó, Universal Package là chuẩn hỗ trợ đóng gói và lưu trữ MỌI LOẠI FILE (từ file nhị phân, bộ cài exe, thư mục media hỗn hợp cho đến dữ liệu AI models khổng lồ hàng trăm GB). Nó quản lý phiên bản cực tốt và tối ưu download nhờ công nghệ deduplication (chỉ tải các bit dữ liệu thay đổi - delta patch thay vì kéo lại nguyên file 100GB).

[NÂNG CAO]
Q10: Quy tắc đặt Phiên bản (Versioning) cho Universal Packages được quy định như thế nào? SemVer là gì?
A10: Universal Packages yêu cầu định dạng phiên bản phải tuân theo chuẩn Semantic Versioning (SemVer) nghiêm ngặt (dạng `Major.Minor.Patch`, ví dụ `1.2.3`). 
- MAJOR (1): Tính năng mới, có thể gây lỗi tương thích (breaking changes).
- MINOR (2): Tính năng mới, nhưng vẫn tương thích ngược (backward compatible).
- PATCH (3): Chỉ là bản vá lỗi nhỏ (bug fixes).
Bạn không thể dùng các tag bừa bãi như `version_vui_ve` được.

[NÂNG CAO]
Q11: Khi một pipeline (sử dụng npm hoặc nuget) cần khôi phục (restore) hoặc đưa (publish) package lên một Feed trong Azure Artifacts, làm sao để pipeline có quyền xác thực?
A11: Pipeline sử dụng tài khoản hệ thống gọi là "Project Collection Build Service" (System token). Bằng cách sử dụng các Task có sẵn như `NuGetAuthenticate@1` hoặc task `npmAuthenticate@0`, hệ thống cấp tự động một Token tạm thời vào thẳng công cụ build giúp đẩy file lên không cần khai báo user/pass thô. Nếu Feed ở Project khác cùng Organization, cần cấu hình Feed đó cấp quyền "Reader/Contributor" cho tài khoản System Token chung của Org.

[NÂNG CAO]
Q12: Retention Policies (Chính sách lưu giữ) trong Azure Artifacts là gì và tại sao admin cần quan tâm?
A12: Azure Artifacts thường được tính phí theo dung lượng tổng GB (có free tier). Nếu build CI liên tục và sinh ra hàng nghìn version package, dung lượng sẽ đầy nhanh chóng. Retention Policies tự động dọn dẹp (delete) các version package quá cũ (ví dụ: giữ lại tối đa 20 versions mới nhất, qua thời gian 30 ngày). Các package đã được promote hoặc tải gân đây có thể cấu hình để tránh bị quét bởi Policy này.

---
### THỰC HÀNH TẠI CHỖ (HANDS-ON)

**Bài thực hành: Tạo Feed và Publish một gói Universal Package bằng Pipeline YAML**
- **Nhiệm vụ:**
  1. Truy cập menu Artifacts trên Azure DevOps, tạo một **Feed mới** tên là `MyTrainingFeed`.
  2. Bật màn hình Code (Repos). Tạo một file văn bản ngẫu nhiên tên `training_data.txt` với nội dung bất kỳ trong repo.
  3. Viết thêm `azure-pipelines.yml` trong Repo đó. Thiết lập 1 job sử dụng task `UniversalPackages@0`. Cấu hình task này với command `publish`, trỏ tới package bạn lấy là `my-first-package`, version là `1.0.0`, thư mục nguồn là nơi chứa file `training_data.txt` và Feed xuất bản là `MyTrainingFeed`.
  4. Chạy Pipeline. Khi Pipeline báo màu xanh (Success), quay lại tab **Artifacts** -> chọn Feed `MyTrainingFeed`, kiểm tra xem gói `my-first-package` đã xuất hiện với version `1.0.0` chưa, bấm vào để test download.
- **Mục tiêu test:** Đảm bảo ứng viên biết cách tạo ra một Feed mới, đồng thời hiểu rõ luồng tự động đẩy dữ liệu đóng gói (Publish) từ một file mã nguồn bằng công cụ Pipeline CI lên khu vực Artifact Registry.
