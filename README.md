# Zalo Bot using zlapi

Bot chat Zalo được xây dựng bằng thư viện `zlapi` (https://github.com/Its-VrxxDev/zlapi).

## 📋 Yêu cầu

- Python >= 3.7
- zlapi library

## 🔧 Cài đặt

### 1. Cài đặt thư viện
```bash
pip install -r requirements.txt
```

Hoặc cài đặt trực tiếp từ GitHub:
```bash
pip install git+https://github.com/Its-VrxxDev/zlapi.git
```

### 2. Lấy IMEI và Cookies

Để bot hoạt động, bạn cần:
- **Phone**: Số điện thoại tài khoản Zalo
- **Password**: Mật khẩu tài khoản Zalo
- **IMEI**: Device ID (lấy từ extension được cung cấp bởi tác giả zlapi)
- **Cookies**: Session cookies (lấy từ extension tương tự)

**Cách lấy IMEI & Cookies:**
1. Tải extension từ link trong GitHub repo zlapi
2. Đăng nhập vào https://chat.zalo.me
3. Nhấn vào extension để lấy IMEI và Cookies

### 3. Cấu hình biến môi trường

Tạo file `.env` hoặc set biến môi trường:

```bash
# Linux/Mac
export ZALO_PHONE="0123456789"
export ZALO_PASSWORD="your_password"
export ZALO_IMEI="your_imei_here"
export ADMIN_IDS="user_id1,user_id2"
export DEBUG="false"

# Windows (PowerShell)
$env:ZALO_PHONE="0123456789"
$env:ZALO_PASSWORD="your_password"
$env:ZALO_IMEI="your_imei_here"
$env:ADMIN_IDS="user_id1,user_id2"
$env:DEBUG="false"
```

## 🚀 Chạy Bot

```bash
python index.py
```

## 📝 Lệnh Bot

### Lệnh cơ bản:
- `!help` - Xem danh sách lệnh
- `!ping` - Kiểm tra bot có chạy không
- `!hello` - Chào bot
- `!info` - Xem thông tin người dùng

### Lệnh Admin (cần có User ID trong ADMIN_IDS):
- `!admin status` - Kiểm tra trạng thái bot
- `!admin broadcast [message]` - Gửi tin nhắn broadcast

## 🛠️ Chỉnh sửa & Mở rộng

Để thêm lệnh mới, chỉnh sửa class `ZaloBotHandler` trong file `index.py`:

```python
def handle_command(self, command, user_id, thread_id, thread_type, message_object):
    # Thêm case mới ở đây
    elif cmd == 'command_name':
        self.send(Message(text='Response'), thread_id, thread_type)
```

## ⚠️ Lưu ý

- Bot sử dụng tài khoản Zalo thực (không phải official API)
- Sử dụng bot một cách có trách nhiệm
- Zalo có thể cấm tài khoản nếu phát hiện sử dụng không hợp lệ

## 📚 Tài liệu thêm

- zlapi GitHub: https://github.com/Its-VrxxDev/zlapi
- zlapi Documentation: https://vrxx1337.vercel.app/zlapi/docs/lastest

## 📞 Hỗ trợ

Nếu có vấn đề, kiểm tra:
1. IMEI và Cookies có đúng không
2. Credentials có chính xác không
3. Kết nối internet có ổn định không
4. Xem logs chi tiết bằng cách set `DEBUG=true`

---

**Tác giả**: Its-VrxxDev (https://github.com/Its-VrxxDev)
