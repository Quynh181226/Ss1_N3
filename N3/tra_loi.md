# Bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng tổng hợp xử lý từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong các công việc T1, T2, T3 — đúng phạm vi yêu cầu. | `git add src/tasks.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | Giữ | Đổi `t.due < today` thành `t.dueDate < today` trong hàm `overdue` — đúng phạm vi yêu cầu. | `git add src/filters.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | Bỏ | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` ngoài phạm vi yêu cầu. | `git restore src/app.js` |
| `package.json` | Bỏ | Agent tự ý thêm trường `"version": "1.0.1"` ngoài phạm vi yêu cầu. | `git restore package.json` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tự tạo (`?? src/tasks.backup.js` trong `git status`), không thuộc dự án. | `Remove-Item src/tasks.backup.js` |
| `data/tasks.json` (`data/`) | Giữ nguyên (ngoài git) | Dữ liệu thật của nhóm nằm ngoài git (đã được `.gitignore` bỏ qua, hiển thị `!! data/`), không được xóa hoặc sửa. | Không tác động (kiểm tra bằng `git status --short --ignored`) |

## Kiểm tra kết quả

- `git show --stat HEAD`: chỉ gồm `src/filters.js` và `src/tasks.js`, thông điệp commit là `Đổi tên trường ngày hạn thành dueDate`.
- `git status --short --ignored`: chỉ còn `!! data/`.
- `npm test`: `# tests 4`, `# pass 4`, `# fail 0`.
- `node kiem_tra.js`: `10/10 mục đạt`.
