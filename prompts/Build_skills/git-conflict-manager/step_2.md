# NHIỆM VỤ: THIẾT KẾ KỸ THUẬT GIT CONFLICT MANAGER

## 1. Context

Trước đó, bạn đã thực hiện Repository Discovery cho ý tưởng `git-conflict-manager` và tạo tài liệu:

`docs/git-conflict-manager/repository-discovery.md`

Nhiệm vụ hiện tại là sử dụng kết quả discovery để xây dựng tài liệu thiết kế kỹ thuật chi tiết cho skill.

Đọc và sử dụng discovery document làm nguồn thông tin chính. Không tự giả định các đặc điểm của repository khi chưa có bằng chứng.

## 2. Mục tiêu của skill

Xây dựng skill hỗ trợ người dùng:

- Chọn một target branch cần phân tích.
- Phân tích khả năng conflict khi merge `master` vào target branch.
- Xác định các file và vùng code có conflict.
- Truy vết commit tạo ra các thay đổi liên quan.
- Xác định developer có liên quan dựa trên Git metadata.
- Phân tích nguyên nhân conflict.
- Tổng hợp danh sách developer cần phối hợp xử lý.
- Xuất báo cáo Markdown.

Skill chỉ phân tích và báo cáo. Không tự động sửa code hoặc giải quyết conflict.

## 3. Các quyết định nghiệp vụ đã thống nhất

1. Source branch mặc định: `master`.
2. Target branch: Người dùng lựa chọn.
3. Có thể phân tích các branch như `develop`, `test` và những branch phù hợp khác.
4. Developer identification: Dựa trên Git commit metadata.
5. Không có mapping developer → Scrum team.
6. Không suy đoán team từ tên developer hoặc tên file.
7. Remote synchronization: Kiểm tra trạng thái local và remote.
8. Nếu cần fetch, phải thông báo và chờ người dùng xác nhận.
9. Không tự động merge, rebase, checkout, reset hoặc push.
10. Chỉ tạo báo cáo, không thay đổi source code.

## 4. Nội dung cần thiết kế

### 4.1. Architecture

Thiết kế kiến trúc tổng thể, trách nhiệm từng module và luồng dữ liệu.

### 4.2. User interaction

Thiết kế cách skill tiếp nhận yêu cầu, lựa chọn target branch và xác nhận fetch.

### 4.3. Conflict detection

Xác định chiến lược phát hiện conflict chính xác, tương thích với môi trường thực tế.

Phải phân biệt:

- Changed files.
- Potential conflict files.
- Actual merge conflicts.

### 4.4. Commit investigation

Thiết kế cách truy xuất commit, author, committer và vùng code thay đổi.

Không chỉ sử dụng commit mới nhất hoặc toàn bộ contributor của một file để xác định người liên quan.

### 4.5. Root cause analysis

Thiết kế phương pháp phân tích nguyên nhân dựa trên bằng chứng Git và code diff.

Phân biệt kết quả đã xác minh với nhận định của AI.

### 4.6. Developer attribution

Thiết kế cách xác định:

- Related contributors.
- Affected developers.
- Suggested coordinators.

Không đồng nhất người tạo commit với người chịu trách nhiệm fix.

### 4.7. Report generation

Thiết kế báo cáo Markdown bao gồm:

- Executive Summary.
- Conflict Details.
- Root Cause Analysis.
- People Requiring Attention.
- Unresolved Investigation.

### 4.8. Safety & error handling

Thiết kế các biện pháp bảo vệ repository, xử lý lỗi Git, branch không tồn tại, working tree không sạch, remote unavailable và dữ liệu không đầy đủ.

## 5. Yêu cầu về thiết kế

- Mọi quyết định kỹ thuật phải có căn cứ từ Repository Discovery.
- Không thiết kế dư thừa hoặc chia thành quá nhiều module.
- Ưu tiên Git native commands.
- Chỉ sử dụng scripts khi thực sự cần thiết.
- Không đưa logic nghiệp vụ phức tạp vào shell script nếu AI có thể điều phối và phân tích an toàn hơn.
- Phân biệt rõ phần deterministic processing và AI reasoning.
- Không tạo ra những kết luận mà Git evidence không hỗ trợ.

## 6. Output

Tạo tài liệu:

`docs/git-conflict-manager/technical-design.md`

Tài liệu phải đủ chi tiết để một developer hoặc AI coding agent khác có thể triển khai skill mà không phải tự thiết kế lại nghiệp vụ.

Không triển khai skill ở giai đoạn này.

## 7. Final review

Sau khi hoàn thành:

- Kiểm tra tính nhất quán giữa discovery và technical design.
- Liệt kê các giả định chưa được xác minh.
- Liệt kê các quyết định còn cần người dùng xác nhận.
- Không tự chuyển sang implementation.

Hãy lên ý tưởng và gen file ý tưởng cho tôi review nhé.
