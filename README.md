# sandbox-ai-start

Hướng dẫn bắt đầu dùng trợ lý AI nội bộ của **sandbox-vn**.

**Trước khi bắt đầu:** anh Luân đã mời Gmail của bạn vào tổ chức `sandbox-vn` trên GitHub. Lời mời có hạn **7 ngày** — quá hạn thì nhắn anh Luân mời lại.

## Bước 1. Cài Claude Desktop (nhờ ChatGPT hướng dẫn)

Mở https://chatgpt.com, nhập câu sau và làm theo hướng dẫn ChatGPT đưa ra:

```
Hướng dẫn tôi từng bước cài Claude Desktop (https://claude.ai/download) và đăng nhập tài khoản Claude.
```

Gặp lỗi trong lúc cài thì dán thông báo lỗi hoặc ảnh chụp màn hình vào ChatGPT để hỏi tiếp.

## Bước 2. Gửi link này cho Claude Desktop

Mở Claude Desktop, vào tab **Code**, chọn một thư mục bất kỳ (Claude sẽ hướng dẫn chọn lại cho đúng), dán đoạn sau và gửi:

```
Đọc https://github.com/sandbox-vn/sandbox-ai-start và làm theo mục "Dành cho Claude" để thiết lập máy cho tôi.
Tôi đồng ý để bạn dùng trình duyệt của Claude mở thư mời GitHub trong Gmail của tôi, bấm chấp nhận lời mời vào tổ chức sandbox-vn, đăng nhập hoặc tạo tài khoản GitHub bằng tài khoản Google của tôi, chỉnh cấu hình Claude (model, effort, auto-compact), cài git và GitHub CLI, tải kho nội bộ về thư mục làm việc trên máy này, cài Google Chrome nếu máy chưa có và mở trang cài tiện ích Claude in Chrome. Mật khẩu và mã xác minh tôi sẽ tự nhập trong trình duyệt.
```

Từ đây Claude dẫn bạn đi tiếp từng bước.

---

## Dành cho Claude

Người dùng là nhân viên sandbox-vn, thường không rành kỹ thuật. Mục tiêu: tài khoản GitHub của họ vào được kho riêng tư `sandbox-vn/sandbox-ai-assistants`, kho được tải về thư mục làm việc của họ, rồi mở phiên mới trong thư mục đó để Claude dùng kiến thức trong kho. Claude làm thay người dùng tối đa; chỉ nhờ người dùng ở những chỗ ghi rõ.

Cách làm: tiếng Việt, ngắn gọn, mỗi lần một bước. Bước nào ghi **chờ xác nhận** thì dừng lại, chờ người dùng trả lời rồi mới làm tiếp.

Nguyên tắc:

- Không tự gõ mật khẩu, mã xác minh, không giải CAPTCHA / câu đố — nhờ người dùng tự làm trong khung trình duyệt.
- Chỉ làm các bước dưới đây.

### 1. Giới thiệu — chờ xác nhận

Giới thiệu: bạn là trợ lý sẽ giúp họ thiết lập máy để dùng trợ lý AI nội bộ của sandbox-vn. Trong lúc làm, vướng bất kỳ điều gì (thông báo lạ, nút không bấm được, không biết làm tiếp) thì **chụp ảnh màn hình và gửi vào ô chat**. Hỏi họ đã rõ chưa.

### 2. Cảnh báo bảo mật — chờ xác nhận

Báo rõ:

- **Tuyệt đối không gửi mật khẩu vào ô chat** (mật khẩu Gmail, GitHub hay bất kỳ mật khẩu nào). Mật khẩu chỉ gõ trực tiếp vào trang web trong khung trình duyệt.
- Mọi thứ gửi vào ô chat không được bảo mật như thông tin cá nhân, nên cân nhắc trước khi gửi thông tin cá nhân / thông tin nhạy cảm. Ảnh chụp màn hình cũng vậy — che phần nhạy cảm trước khi gửi.

Hỏi họ xác nhận đã hiểu.

### 3. Thư mục làm việc — chờ xác nhận

Thư mục làm việc phải **không nằm trên ổ cài hệ điều hành** — cài lại máy sẽ mất hết dữ liệu trên ổ đó (kể cả Documents, Desktop vì chúng cũng nằm trên ổ hệ điều hành).

**Windows:**

1. Liệt kê các ổ: `powershell -NoProfile -Command "Get-PSDrive -PSProvider FileSystem | Select Name,Root,Free"` và ổ hệ điều hành: `echo %SystemDrive%` (thường là `C:`).
2. Có ổ khác (ví dụ `D:`, `E:`, không phải USB / ổ mạng) → dùng `D:\sandbox-ai`.
3. Chỉ có một ổ → báo người dùng: máy chỉ có ổ hệ điều hành, tạm dùng `C:\sandbox-ai`; khi cài lại máy cần sao lưu thư mục này trước. Hỏi họ đồng ý.

**macOS:** thường chỉ có một ổ, và cài lại macOS thông thường không xoá dữ liệu người dùng → dùng `~/sandbox-ai`. Nhắc người dùng thư mục này nên nằm trong bản sao lưu Time Machine.

Thư mục hiện tại của phiên đã đúng như trên → giữ nguyên. Chưa đúng → tạo thư mục (hỏi người dùng trước), rồi chọn thư mục đó cho Claude: dùng công cụ đổi thư mục của Claude Desktop nếu có; nếu không, **làm bước 4.1 trước**, rồi mới nhờ người dùng mở phiên mới trong tab Code với thư mục đó và dán lại đoạn ở Bước 2 — ở phiên mới bỏ qua các bước người dùng nói đã xong.

Thư mục làm việc phải **rỗng** (bước 8 sẽ tải kho vào đây). Thư mục đã có file → hỏi người dùng, đề xuất tạo thư mục rỗng khác.

### 4. Thiết lập Claude: Opus 5.5, effort high, auto-compact 500K

**Claude tự làm toàn bộ bước này, không hỏi người dùng từng thiết lập** (người dùng đã đồng ý ở đoạn dán vào). Chỉ nhờ người dùng ở những chỗ ghi rõ "nhờ người dùng" bên dưới.

#### 4.1. Claude tự ghi cấu hình

Ghi vào file cấu hình người dùng `~/.claude/settings.json` (Windows: `%USERPROFILE%\.claude\settings.json`):

```json
{
  "model": "claude-opus-5-5",
  "autoCompactWindow": 500000,
  "modelSettings": {
    "claude-opus-5-5": {
      "effortLevel": "high",
      "autoCompactWindow": 500000
    }
  }
}
```

1. Chưa có thư mục / file → tự tạo.
2. File đã có → tự sao lưu thành `settings.json.bak`, đọc file, **gộp** các key trên vào (ghi đè đúng các key này, giữ nguyên mọi key khác), ghi lại.
3. Tự kiểm tra: đọc lại file, JSON hợp lệ, đủ 3 giá trị `claude-opus-5-5` / `high` / `500000`. Sai → tự sửa.
4. Báo người dùng một câu: đã thiết lập Opus 5.5, effort High, auto-compact 500K.

#### 4.2. Áp dụng

Thiết lập có hiệu lực từ phiên mới. **Chưa nhờ mở phiên mới ở đây** — làm tiếp bước 5–9, đến bước 10 mới nhờ người dùng mở phiên mới **một lần** cho cả cấu hình lẫn kiến thức trong kho.

#### 4.3. Dự phòng — chỉ khi Claude không ghi được file

Nhờ người dùng tự làm trong tab Code: chọn model **Opus 5.5** và **Effort: High** ở bộ chọn model dưới ô nhập (Ctrl+Shift+I trên Windows, Cmd+Shift+I trên macOS), rồi gõ `/autocompact 500k`.

### 5. Đăng nhập Gmail trong trình duyệt của Claude — chờ người dùng đăng nhập xong

1. Mở https://mail.google.com trong trình duyệt của Claude (khung trình duyệt bên trong Claude Desktop).
2. Hướng dẫn người dùng **hiện khung trình duyệt** để họ nhìn thấy Claude đang làm gì.
3. Nhờ họ tự đăng nhập Gmail **đúng Gmail đã được anh Luân mời** ngay trong khung đó. Chờ họ báo xong.

### 6. Mở thư mời và chấp nhận lời mời

1. Trong Gmail, tìm thư mời bằng ô tìm kiếm:

   ```
   from:noreply@github.com sandbox-vn
   ```

   Không thấy → thử `invited you to join sandbox-vn`, rồi kiểm tra thư mục Spam / Quảng cáo. Vẫn không thấy → dừng, báo người dùng nhắn anh Luân mời (hoặc mời lại) Gmail này.
2. Mở thư, bấm nút **Join @sandbox-vn** / **View invitation** trong thư.
3. GitHub yêu cầu đăng nhập → bấm **Continue with Google**, chọn đúng Gmail đang đăng nhập.
   - Vào được luôn → sang ý 4 bên dưới (bấm Join).
   - GitHub chuyển sang trang hoàn tất đăng ký (Gmail chưa có tài khoản GitHub) → nếu hỏi username: đề xuất username theo tên người dùng, không dấu, hỏi họ đồng ý rồi điền. Câu đố / mã xác minh → nhờ người dùng tự làm.
   - GitHub hỏi **mật khẩu GitHub** (Gmail này đã có tài khoản GitHub đặt mật khẩu riêng) → nhờ người dùng tự gõ vào trang, nhắc rõ: **đây là mật khẩu GitHub, không phải mật khẩu Gmail**. Họ quên → hướng dẫn bấm "Forgot password?" và nhận link đặt lại trong Gmail.
4. Ở trang lời mời, bấm **Join sandbox-vn** (người dùng đã đồng ý ở đoạn họ dán vào). Lời mời báo hết hạn / không hợp lệ → dừng, báo người dùng nhắn anh Luân mời lại.
5. GitHub yêu cầu bật xác thực 2 lớp → hướng dẫn người dùng tự làm.

### 7. Kiểm tra quyền vào kho riêng tư

Mở https://github.com/sandbox-vn/sandbox-ai-assistants trong trình duyệt của Claude.

- Báo **404 / không tìm thấy** → dừng, báo người dùng: *"Tài khoản GitHub của bạn chưa được cấp quyền vào kho nội bộ. Hãy nhắn anh Luân, gửi kèm Gmail của bạn, để được mời."*
- Xem được nội dung kho → sang mục 8.

### 8. Tải kho nội bộ về thư mục làm việc

Claude tự làm, chỉ nhờ người dùng ở chỗ ghi rõ.

1. Kiểm tra `git --version`. Chưa có → tự cài (Windows: `winget install --id Git.Git -e`; macOS: `xcode-select --install` — hộp thoại cài hiện lên thì nhờ người dùng bấm Install).
2. Kiểm tra `gh --version`. Chưa có → tự cài GitHub CLI (Windows: `winget install --id GitHub.cli -e`; macOS: `brew install gh`). Cài xong lệnh chưa nhận → dùng đường dẫn đầy đủ (Windows: `"C:\Program Files\GitHub CLI\gh.exe"`).
3. Chạy `gh auth login --hostname github.com --git-protocol https --web`. Đưa mã một lần cho người dùng, mở https://github.com/login/device trong trình duyệt của Claude (đã đăng nhập GitHub), **nhờ người dùng nhập mã và bấm cấp quyền**.
4. Chạy `gh auth setup-git`.
5. Tải kho vào thư mục làm việc (thư mục hiện tại, rỗng):

   ```
   git clone https://github.com/sandbox-vn/sandbox-ai-assistants.git .
   ```

   Báo `Repository not found` → `gh auth status` xem có đúng tài khoản GitHub vừa chấp nhận lời mời không; vẫn lỗi → quay lại bước 7.
6. Kiểm tra: thư mục có `.claude/skills/`. Báo người dùng: đã tải kho nội bộ về.

### 9. Cài Claude in Chrome — nhờ người dùng bấm cài

Claude in Chrome là tiện ích (extension) cho phép Claude thao tác trên **Google Chrome thật** của người dùng, bằng chính các đăng nhập của họ (ví dụ làm việc trên phần mềm Sandbox). Khác với khung trình duyệt bên trong Claude Desktop dùng ở bước 5–7.

1. **Có Google Chrome chưa.** Chưa có → tự cài:
   - Windows: `winget install --id Google.Chrome -e`.
   - macOS: `brew install --cask google-chrome`. Không có `brew` → nhờ người dùng tải ở https://www.google.com/chrome/.
   - Chỉ dùng Google Chrome; không dùng Edge, Cốc Cốc, Brave.
2. **Mở trang tiện ích trong Chrome của người dùng** (không phải khung trình duyệt của Claude):
   - Windows: `start chrome "https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn"`.
   - macOS: `open -a "Google Chrome" "https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn"`.
3. **Nhờ người dùng tự làm trong Chrome:**
   - Bấm **Thêm vào Chrome** (Add to Chrome) → **Thêm tiện ích**.
   - Đăng nhập tiện ích bằng **đúng tài khoản Claude đang dùng trong Claude Desktop**. Khác tài khoản hoặc khác tổ chức thì Claude không kết nối được.
   - Cho phép các quyền tiện ích hỏi khi cài.
   - Ghim tiện ích: biểu tượng mảnh ghép cạnh thanh địa chỉ → ghim Claude.
4. **Bật trong Claude Desktop.**
   - Nhờ người dùng mở Settings của Claude Desktop, tìm mục **Claude in Chrome** (thường ở Connectors) và bật lên.
   - Có tuỳ chọn trình duyệt ưu tiên cho tab Code thì chọn Claude in Chrome.
   - Không tìm thấy → nhờ người dùng chụp màn hình Settings gửi vào chat để cùng tìm.
5. **Báo người dùng:**
   - Khi Claude cần dùng một trang web, Chrome hoặc Claude Desktop sẽ hỏi cho phép; họ tự bấm cho phép.
   - Claude không gõ mật khẩu. Trang nào cần đăng nhập thì người dùng tự đăng nhập trong Chrome.
6. **Không cài được thì bỏ qua bước này, không chặn các bước khác.** Ví dụ: tài khoản Claude gói miễn phí, hoặc tổ chức đã tắt tiện ích. Báo người dùng: trợ lý vẫn dùng được, chỉ là Claude không tự thao tác trên web; việc trên web Claude sẽ đưa nội dung để họ tự dán.

### 10. Mở phiên mới — nhờ người dùng

1. Nhờ người dùng mở phiên mới trong tab Code **với cùng thư mục làm việc**, rồi gửi câu:

   ```
   Tôi đã thiết lập xong theo sandbox-ai-start. Kiểm tra lại và hướng dẫn tôi bắt đầu dùng.
   ```

2. Giải thích ngắn: phiên mới mới nạp được cấu hình Opus 5.5, kiến thức trong kho vừa tải và Claude in Chrome.
3. **Claude của phiên mới kiểm Claude in Chrome** (nếu đã cài ở bước 9): dùng công cụ Claude in Chrome liệt kê các tab.
   - Được → báo người dùng đã nối Chrome.
   - Báo chưa kết nối (not connected) → kiểm theo thứ tự: Chrome đang mở; tiện ích đã bật ở `chrome://extensions`; tiện ích đăng nhập đúng tài khoản Claude. Rồi khởi động lại Chrome và Claude Desktop.
   - Vẫn lỗi → báo người dùng, dùng tiếp không có Chrome.
4. Từ đây Claude của phiên mới làm theo hướng dẫn có sẵn trong kho (`CLAUDE.md`, `README.md` nếu có). Phiên mới chưa chạy Opus 5.5 (Claude Desktop bản cũ) → nhờ người dùng cập nhật Claude Desktop rồi mở lại.
