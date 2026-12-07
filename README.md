# sandbox-ai-start

Điểm bắt đầu để dùng các skill / plugin Claude nội bộ của **sandbox-vn**.

Repo này chỉ chứa hướng dẫn cài đặt. Nội dung thật (các plugin, skill, danh mục) nằm trong repo private `sandbox-vn/sandbox-ai-assistants` — chỉ thành viên của organization `sandbox-vn` trên GitHub mới truy cập được.

## Cách dùng nhanh

Mở Claude Code và gõ:

```
Đọc https://github.com/sandbox-vn/sandbox-ai-start và cài đặt theo hướng dẫn trong đó.
```

Claude sẽ kiểm tra điều kiện, cài marketplace và plugin `start-here`. Sau khi cài, hỏi Claude *"Có những skill nội bộ nào?"* để xem danh mục.

## Điều kiện cần có

1. Đã cài **Claude Code** và đăng nhập.
2. Tài khoản GitHub của bạn đã được **thêm vào organization `sandbox-vn`**. Nếu chưa, liên hệ admin của organization.
3. Máy có `git` và đăng nhập GitHub **không cần gõ mật khẩu** (Claude Code tải repo bằng `git` của máy) — một trong hai cách:
   - **HTTPS (dễ nhất):** cài GitHub CLI, chạy `gh auth login` rồi `gh auth setup-git`. Nếu máy không có SSH key GitHub, đặt thêm biến môi trường `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`.
   - **SSH:** SSH key đã thêm vào GitHub và nạp vào `ssh-agent` (không hỏi passphrase).
4. Kiểm tra: lệnh sau in ra danh sách nhánh, không hỏi gì là được.

   ```
   GIT_TERMINAL_PROMPT=0 git ls-remote https://github.com/sandbox-vn/sandbox-ai-assistants.git
   ```

   Dùng SSH thì kiểm tra bằng `ssh -T git@github.com`.

## Cài đặt thủ công

Trong Claude Code:

```
/plugin marketplace add sandbox-vn/sandbox-ai-assistants
/plugin install start-here@sandbox-ai-assistants
```

Plugin `start-here` chứa danh mục: có những plugin nào, dành cho phòng ban nào, cài thêm bằng lệnh gì.

## Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách xử lý |
|---|---|---|
| `Repository not found` | Tài khoản chưa thuộc org `sandbox-vn`, hoặc máy đăng nhập GitHub bằng tài khoản khác | Nhờ admin thêm vào org; kiểm tra `ssh -T git@github.com` hiện đúng tên tài khoản |
| `Permission denied (publickey)` | Máy chưa có SSH key trên GitHub | Dùng cách HTTPS ở mục Điều kiện (`gh auth login` + `gh auth setup-git` + `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`) |
| Lệnh `/plugin` không tồn tại | Đang dùng Claude trên web / app chat, không phải Claude Code | Xem mục dưới |

## Người dùng Claude trên web / app (không dùng Claude Code)

Lệnh `/plugin` chỉ có trong Claude Code. Nếu bạn dùng Claude trên claude.ai hoặc app desktop dạng chat, skill nội bộ sẽ do admin cài cho cả tổ chức — liên hệ admin để được bật.

---

## Dành cho Claude

Khi người dùng yêu cầu cài đặt theo hướng dẫn này:

1. Kiểm tra quyền truy cập: `GIT_TERMINAL_PROMPT=0 git ls-remote https://github.com/sandbox-vn/sandbox-ai-assistants.git` (máy dùng SSH: `git ls-remote git@github.com:sandbox-vn/sandbox-ai-assistants.git`). Nếu báo `Repository not found` → dừng, báo người dùng cần được thêm vào org `sandbox-vn`.
2. Hướng dẫn người dùng chạy hai lệnh ở mục "Cài đặt thủ công" (lệnh `/plugin` do người dùng gõ).
3. Sau khi cài xong, dùng skill `start-here` để giới thiệu danh mục và gợi ý plugin phù hợp với công việc của người dùng.

Không làm gì ngoài các bước trên.
