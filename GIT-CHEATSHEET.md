# Git Cheat Sheet (15 lệnh cốt lõi)

1. `git init` — Khởi tạo repo Git mới trong thư mục hiện tại.
2. `git clone <url>` — Sao chép repo từ remote (ưu tiên SSH `git@github.com:...`) về máy.
3. `git remote -v` — Kiểm tra tên và URL remote (`origin`) để tránh gõ sai (vd: `orgin`).
4. `git status` — Xem trạng thái untracked, staged, conflict hoặc nhánh đang lệch bao nhiêu commit.
5. `git add <file>` — Đưa thay đổi vào staging area trước khi commit.
6. `git restore --staged <file>` — Gỡ file khỏi staging nhưng giữ nguyên nội dung đã sửa trong working tree.
7. `git commit -m "<msg>"` — Lưu snapshot vào lịch sử; dùng nháy đơn/tránh `!` trong Bash để không dính history expansion.
8. `git switch -c <branch>` — Tạo và chuyển sang nhánh mới ngay lập tức.
9. `git switch <branch>` — Chuyển qua lại giữa các nhánh (nhớ dọn hoặc stash thay đổi dở trước).
10. `git fetch` — Tải metadata/object mới từ remote và cập nhật `origin/<branch>`, chưa đụng nhánh local.
11. `git log --oneline main..origin/main` — So sánh xem remote có commit nào mà nhánh `main` local chưa có.
12. `git pull` — Kéo và hợp nhất thay đổi từ remote về nhánh hiện tại (thường fast-forward nếu không lệch).
13. `git merge <branch>` — Gộp nhánh vào nhánh hiện tại; nếu xung đột thì sửa marker, `git add`, rồi chốt merge commit.
14. `git stash push -m "<msg>"` / `git stash pop` — Cất tạm thay đổi chưa commit để đổi nhánh, rồi lấy lại và xóa stash.
15. `git revert <commit>` & `git reset --soft HEAD~n` — `revert` tạo commit đảo ngược (an toàn cho lịch sử chung); `reset --soft` lùi `HEAD` nhưng giữ staging để gộp commit local.

## Alias đang dùng
- `git st` -> `status -sb`
- `git lg` -> `log --oneline --graph --decorate --all -n 15`
- `git unstage` -> `restore --staged`