# Nova AI — Hướng dẫn deploy

## Bước 1: Deploy Cloudflare Worker (backend)

### 1.1 Tạo tài khoản Cloudflare
- Vào: https://workers.cloudflare.com
- Đăng ký miễn phí (không cần thẻ tín dụng)
- Free plan: 100,000 request/ngày — quá đủ dùng cá nhân

### 1.2 Tạo Worker mới
1. Đăng nhập → vào **Workers & Pages**
2. Nhấn **Create** → **Create Worker**
3. Đặt tên: `nova-ai` → nhấn **Deploy**
4. Nhấn **Edit code**
5. Xóa code mặc định → dán toàn bộ nội dung file `worker.js` vào
6. Nhấn **Deploy**

### 1.3 Thêm API key (quan trọng!)
1. Vào Worker vừa tạo → tab **Settings** → **Variables**
2. Cuộn xuống **Environment Variables** → nhấn **Add variable**
3. Điền:
   - Variable name: `ANTHROPIC_API_KEY`
   - Value: API key của bạn từ console.anthropic.com
   - ✔ Tick **Encrypt** (để giấu key)
4. Nhấn **Save and deploy**

### 1.4 Lấy Worker URL
- Sau khi deploy, URL có dạng: `https://nova-ai.tênbạn.workers.dev`
- Copy URL này lại

---

## Bước 2: Deploy Frontend lên GitHub Pages

1. Đổi tên file `chat.html` → `index.html`
2. Đổi tên `nova-manifest.json` → `manifest.json`
3. Tạo repo GitHub mới → upload 3 file: `index.html`, `manifest.json`, `sw.js`
4. Settings → Pages → Deploy from main branch
5. Chờ ~1 phút → có link

---

## Bước 3: Kết nối

1. Mở link GitHub Pages trên trình duyệt
2. Nhấn **⚙ Setup**
3. Dán Worker URL vào ô đầu tiên
4. Đặt tên AI (mặc định là Nova)
5. Thêm nhân cách nếu muốn (tùy chọn)
6. Nhấn **Lưu** → chat ngay!

---

## Tùy chỉnh nhân cách

Trong ô "Nhân cách" khi Setup, bạn có thể viết thêm kiểu:
- "Bạn là trợ lý học tập, giải thích mọi thứ đơn giản..."
- "You are a coding assistant, always provide code examples..."
- "Bạn hài hước, hay dùng emoji, thích nói chuyện vui vẻ..."

---

## Ghi nhận API key ở đâu?

- Vào: https://console.anthropic.com
- Tạo tài khoản → API Keys → Create Key
- Free tier có $5 credit để thử

---

## Lưu ý bảo mật

- API key chỉ nằm trong Cloudflare Worker (phía server) — người dùng không thể thấy
- Frontend (GitHub Pages) chỉ giao tiếp với Worker URL của bạn
- Không bao giờ để API key trong file HTML/JS public
