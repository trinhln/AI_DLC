# NHIỆM VỤ: REPOSITORY DISCOVERY CHO GIT CONFLICT MANAGER

## 1. Mục tiêu

Khảo sát repository hiện tại để thu thập thông tin kỹ thuật cần thiết cho việc thiết kế skill `git-conflict-manager`.

Skill này có nhiệm vụ phân tích conflict giữa branch `master` và một target branch do người dùng lựa chọn (ví dụ: `develop`, `test`), truy tìm nguyên nhân conflict, xác định developer có commit liên quan và tạo báo cáo Markdown.

Ở giai đoạn này, chỉ thực hiện khảo sát và phân tích. Không triển khai skill, không thay đổi source code và không thực hiện merge.

## 2. Phạm vi khảo sát

### 2.1. Git repository và branch strategy

Kiểm tra:

- Git version.
- Repository root.
- Các remote hiện có.
- Local branches và remote-tracking branches.
- Trạng thái tracking giữa local branch và remote.
- Quy ước sử dụng `master`, `develop`, `test`.
- Các giới hạn hoặc đặc điểm đáng chú ý trong lịch sử commit.

Không giả định rằng local branches luôn đồng bộ với remote.

### 2.2. Khả năng phát hiện conflict

Đánh giá các Git commands có thể sử dụng:

- `git merge-base`
- `git merge-tree`
- `git diff`
- `git diff --name-status`
- `git log`
- `git show`
- `git blame`

Làm rõ:

- Cách mô phỏng merge `master` vào target branch mà không thay đổi working tree.
- Cách phát hiện và phân loại các loại conflict.
- Cách xác định các vùng code bị conflict.
- Khả năng xử lý rename, delete, add/add và content conflict.
- Các giới hạn của Git commands theo Git version hiện tại.

### 2.3. Developer identification

Khảo sát khả năng truy xuất:

- Author name và email.
- Committer name và email.
- Commit hash.
- Commit date.
- Commit message.
- Các commit liên quan đến một vùng code cụ thể.

Hiện tại chưa có cơ chế mapping developer với Scrum team.

Do đó, không xây dựng hoặc giả định mapping team. Chỉ sử dụng thông tin thực tế từ Git metadata.

### 2.4. Remote synchronization

Đánh giá cách kiểm tra local branches so với remote-tracking branches.

Đề xuất quy trình:

1. Kiểm tra dữ liệu local hiện có.
2. Xác định dữ liệu remote có thể đã cũ.
3. Thông báo cho người dùng khi cần fetch.
4. Chỉ thực hiện fetch sau khi người dùng xác nhận.
5. Không tự động merge, rebase hoặc checkout.

### 2.5. Kiro skill conventions

Khảo sát cấu trúc skill hiện có trong repository và các quy ước liên quan.

Đặc biệt, xác định:

- Vị trí phù hợp để đặt skill.
- Quy ước viết `SKILL.md`.
- Cách tham chiếu các reference files.
- Quy ước sử dụng scripts.
- Các giới hạn về quyền thực thi shell commands.

Không thay đổi steering hoặc skill hiện có.

## 3. Kết quả đầu ra

Tạo tài liệu:

`docs/git-conflict-manager/repository-discovery.md`

Tài liệu cần có:

1. Repository & Git Environment.
2. Branch Strategy.
3. Conflict Detection Capabilities.
4. Commit & Developer Identification.
5. Remote Synchronization.
6. Kiro Skill Conventions.
7. Technical Constraints & Risks.
8. Recommendations for Skill Design.

Mỗi nhận định kỹ thuật quan trọng cần có bằng chứng từ repository hoặc kết quả thực thi Git commands.

Phân biệt rõ:

- Verified: Đã kiểm chứng.
- Inferred: Suy luận từ dữ liệu.
- Unknown: Chưa đủ thông tin.

## 4. Giới hạn thực hiện

- Không thực hiện merge.
- Không thực hiện rebase.
- Không checkout branch.
- Không reset hoặc thay đổi Git history.
- Không sửa source code.
- Không fetch remote nếu chưa có sự xác nhận.
- Không triển khai skill ở giai đoạn này.

Chỉ được tạo tài liệu discovery nêu trên.

## 5. Yêu cầu cuối cùng

Sau khi hoàn thành, trình bày:

- Những phát hiện quan trọng.
- Các giới hạn kỹ thuật.
- Các quyết định thiết kế cần được xác nhận trước khi triển khai skill.

Không tự ý chuyển sang giai đoạn triển khai.
