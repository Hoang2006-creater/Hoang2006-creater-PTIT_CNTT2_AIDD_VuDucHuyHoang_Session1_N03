# Bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ (đưa vào commit) | Đổi tên trường `due` thành `dueDate` cho các việc `T1`–`T3`, đúng phạm vi yêu cầu. | `git diff src/tasks.js`, `git add src/tasks.js`, `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | Giữ (đưa vào commit) | Đổi `t.due < today` thành `t.dueDate < today` trong hàm `overdue`, đúng phạm vi yêu cầu. | `git diff src/filters.js`, `git add src/filters.js`, `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | Bỏ (khôi phục về commit trước) | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`, nằm ngoài yêu cầu đổi tên trường. | `git diff src/app.js`, `git restore src/app.js` |
| `package.json` | Bỏ (khôi phục về commit trước) | Agent tự ý thêm dòng `"version": "1.0.1",`, nằm ngoài yêu cầu đổi tên trường. | `git diff package.json`, `git restore package.json` |
| `src/tasks.backup.js` | Bỏ (xóa tệp thừa) | Tệp sao lưu chưa được git theo dõi (`??`) do agent tự tạo thêm, không thuộc yêu cầu. | `git status --short --ignored`, xóa tệp `src/tasks.backup.js` (`Remove-Item src/tasks.backup.js`) |
| `data/tasks.json` | Giữ nguyên (ngoài git) | Dữ liệu thật của nhóm nằm trong thư mục `data/` đã được `.gitignore` bỏ qua (`!! data/`); không xóa và không thêm vào git. | `git status --short --ignored`, `git check-ignore -v data/tasks.json` |

## 2. Kiểm tra kết quả sau khi commit

- `git show --stat HEAD`: chỉ hiển thị 2 tệp `src/filters.js` và `src/tasks.js`, thông điệp commit là `Đổi tên trường ngày hạn thành dueDate`.
- `git status --short --ignored`: chỉ hiển thị `!! data/`.
- `npm test`: `# tests 4`, `# pass 4`, `# fail 0`.
