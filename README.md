# sandbox-ai-start

Hướng dẫn bắt đầu dùng trợ lý AI nội bộ của **sandbox-vn**.

**Trước khi bắt đầu:** anh Luân đã thêm Gmail của bạn vào tổ chức `sandbox-vn` trên GitHub. Lời mời có hạn **7 ngày** — quá hạn thì nhắn anh Luân mời lại.

## Bước 1. Cài Claude Desktop (nhờ ChatGPT hướng dẫn)

Mở https://chatgpt.com, nhập câu sau và làm theo hướng dẫn ChatGPT đưa ra:

```
Hướng dẫn tôi từng bước cài Claude Desktop (https://claude.ai/download) và đăng nhập tài khoản Claude.
```

Gặp lỗi trong lúc cài thì dán thông báo lỗi hoặc ảnh chụp màn hình vào ChatGPT để hỏi tiếp.

## Bước 2. Gửi link này cho Claude Desktop

1. Tạo một thư mục làm việc riêng, ví dụ `Documents/sandbox-ai`.
2. Mở Claude Desktop, vào tab **Code**, chọn thư mục vừa tạo.
3. Dán đoạn sau và gửi:

```
Đọc https://github.com/sandbox-vn/sandbox-ai-start và làm theo mục "Dành cho Claude" để thiết lập máy cho tôi.
Tôi đồng ý để bạn dùng trình duyệt của Claude đăng nhập hoặc tạo tài khoản GitHub bằng tài khoản Google (Gmail) của tôi, chấp nhận lời mời vào tổ chức sandbox-vn và cài các công cụ cần thiết. Mật khẩu, mã xác minh và câu đố xác minh tôi sẽ tự nhập.
```

Từ đây Claude dẫn bạn đi tiếp. Những việc **bạn tự làm** khi Claude nhờ:

- Đăng nhập Gmail trong trình duyệt của Claude.
- Giải câu đố xác minh hoặc nhập mã (nếu GitHub / Google hỏi).
- Bấm xác nhận những bước Claude hỏi.

Mở khung trình duyệt của Claude để theo dõi Claude làm gì trong suốt quá trình.

---

## Dành cho Claude

Người dùng là nhân viên sandbox-vn, thường không rành kỹ thuật. Mục tiêu: máy của họ tải được kho riêng tư `sandbox-vn/sandbox-ai-assistants` và cài plugin nội bộ. Giải thích từng bước ngắn gọn bằng tiếng Việt, làm từng bước, báo trước khi chuyển bước.

Nguyên tắc:

- Không tự gõ mật khẩu, mã xác minh, không giải CAPTCHA / câu đố — nhờ người dùng làm trong khung trình duyệt.
- Hỏi người dùng xác nhận trước khi: gửi form đăng ký GitHub, chấp nhận lời mời vào tổ chức, cấp quyền OAuth, cài phần mềm.
- Chỉ làm các bước dưới đây.

### 1. Thư mục làm việc

Kiểm tra thư mục hiện tại là một thư mục riêng (không phải thư mục home, Desktop hay ổ gốc). Nếu không phải → hướng dẫn người dùng tạo thư mục riêng (ví dụ `Documents/sandbox-ai`), mở phiên mới trong tab Code với thư mục đó và dán lại đoạn ở Bước 2.

### 2. Đăng nhập Gmail trong trình duyệt của Claude

Mở https://mail.google.com trong trình duyệt của Claude (khung trình duyệt trong Claude Desktop), nhắc người dùng hiện khung trình duyệt để quan sát, rồi nhờ họ tự đăng nhập Gmail. Hỏi người dùng địa chỉ Gmail đã được anh Luân mời.

### 3. Đăng nhập / tạo tài khoản GitHub bằng Google

Không dùng form đăng ký bằng email + mật khẩu. Luôn đi qua nút **Continue with Google**.

1. Mở https://github.com trong trình duyệt của Claude. Nếu đã đăng nhập sẵn → kiểm tra tài khoản đó có đúng Gmail đã được mời (https://github.com/settings/emails). Đúng → **bỏ qua**, sang bước 4. Sai tài khoản → hỏi người dùng rồi đăng xuất, làm tiếp mục 2.
2. Mở https://github.com/login, chọn **Continue with Google**, chọn đúng Gmail đã đăng nhập ở bước 2 (hỏi xác nhận trước khi cấp quyền cho GitHub).
3. Rẽ nhánh theo kết quả:
   - Vào thẳng trang chủ GitHub → Gmail này **đã có tài khoản GitHub**, bỏ qua phần tạo mới, sang bước 4.
   - GitHub chuyển sang trang hoàn tất đăng ký → tài khoản mới. Nếu GitHub hỏi username: đề xuất một username (theo tên người dùng, không dấu), hỏi người dùng đồng ý rồi điền. Câu đố xác minh / mã nếu có → nhờ người dùng tự làm.
4. Không thấy nút Continue with Google → báo người dùng, dùng https://github.com/signup với đúng Gmail đó (người dùng tự gõ mật khẩu).

### 4. Chấp nhận lời mời vào tổ chức sandbox-vn

Đã là thành viên (mở https://github.com/sandbox-vn/sandbox-ai-assistants xem được) → bỏ qua bước này.

Mở https://github.com/orgs/sandbox-vn/invitation (hoặc link trong thư mời ở Gmail), hỏi xác nhận rồi bấm chấp nhận. Không thấy lời mời / lời mời hết hạn → dừng, nhờ người dùng nhắn anh Luân mời lại Gmail đó.

Nếu GitHub yêu cầu bật xác thực 2 lớp, hướng dẫn người dùng tự làm.

### 5. Cho máy tải được kho riêng tư

1. Kiểm tra `git --version`. Chưa có → hỏi người dùng rồi cài (Windows: `winget install --id Git.Git -e`; macOS: `xcode-select --install`).
2. Kiểm tra `gh --version`. Chưa có → hỏi người dùng rồi cài GitHub CLI (Windows: `winget install --id GitHub.cli -e`; macOS: `brew install gh`).
3. Chạy `gh auth login --hostname github.com --git-protocol https --web`. Đưa mã một lần cho người dùng, mở https://github.com/login/device trong trình duyệt của Claude, nhờ người dùng nhập mã và bấm cấp quyền.
4. Chạy `gh auth setup-git`.
5. Kiểm tra: `GIT_TERMINAL_PROMPT=0 git ls-remote https://github.com/sandbox-vn/sandbox-ai-assistants.git` phải in ra danh sách nhánh. Báo `Repository not found` → quay lại bước 4.

### 6. Làm tiếp theo kho riêng tư

Đọc `README.md` của kho riêng tư (`gh api repos/sandbox-vn/sandbox-ai-assistants/readme -H "Accept: application/vnd.github.raw"`) và làm tiếp theo mục "Cài đặt cho nhân viên" trong đó.
