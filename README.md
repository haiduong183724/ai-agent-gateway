# AI Agent Gateway

Nhắn tin cho Claude qua một bot Telegram riêng của bạn. Claude chạy trên chính máy tính của bạn, bằng tài khoản Claude của bạn.

## Cài đặt

Cần Windows 10 hoặc 11 (64-bit x64), mạng, một tài khoản Claude có gói trả phí và Telegram. Không cần quyền quản trị.

Mở **PowerShell**, dán dòng này rồi nhấn Enter:

```powershell
iex (irm https://github.com/haiduong183724/ai-agent-gateway/releases/latest/download/install.ps1)
```

Trình cài tải khoảng 200 MB rồi hướng dẫn bạn ba việc: đăng nhập Claude, tạo bot và dán token, bấm link ghép nối. Dừng giữa chừng thì chạy lại dòng trên để làm tiếp.

Không muốn dùng lệnh: tải file `.zip` trong [Releases](https://github.com/haiduong183724/ai-agent-gateway/releases/latest), giải nén cả thư mục rồi bấm đúp `cai-dat.cmd`.

## Sau khi cài

- Gateway chạy ngầm và tự bật khi bạn đăng nhập Windows. Máy ngủ hoặc tắt thì bot không trả lời.
- Mở **AI Agent Gateway** trong Start Menu để xem trạng thái, tắt, bật, đổi bot hoặc gỡ.
- Cập nhật: chạy lại dòng lệnh cài. Token, ghép nối và các phiên được giữ nguyên.
- Mỗi máy cần một bot riêng.

## An toàn

- Chỉ tài khoản Telegram đã ghép nối dùng được bot.
- Claude chỉ đọc và sửa file trong thư mục `ai-agent-gateway-workspace` của bạn, và hỏi bạn trước mỗi lần sửa.
- Bot token nằm trong một file trên máy bạn, ở `%LOCALAPPDATA%\ai-agent-gateway`. Ai có token thì điều khiển được bot, nên đừng gửi nó cho người khác.
