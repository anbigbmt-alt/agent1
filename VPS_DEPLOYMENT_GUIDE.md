# HƯỚNG DẪN TRIỂN KHAI GOCLAW LÊN VPS (DOMAIN: agent.aiwithsme.com)

Tài liệu này hướng dẫn chi tiết từng bước để cấu hình VPS và GitHub repository để hệ thống CI/CD (GitHub Actions) tự động triển khai mã nguồn GoClaw mỗi khi bạn commit/push code lên repo `https://github.com/anbigbmt-alt/agent1.git`.

---

## BƯỚC 1: CẤU HÌNH SSH KEY TRÊN VPS & GITHUB SECRETS

GitHub Actions cần quyền truy cập vào VPS qua SSH (không cần mật khẩu) để chạy lệnh deploy.

1. **Đăng nhập vào VPS của bạn qua terminal:**
   ```bash
   ssh root@103.97.127.211 -p 2018
   # Nhập mật khẩu: KUjCvMn5zm
   ```

2. **Tạo một cặp SSH Key mới cho GitHub Actions (chạy trên VPS):**
   ```bash
   ssh-keygen -t ed25519 -b 4096 -C "github-actions-deploy" -f ~/.ssh/id_ed25519_github -N ""
   ```

3. **Cấu hình public key để cho phép đăng nhập bằng SSH key này:**
   ```bash
   cat ~/.ssh/id_ed25519_github.pub >> ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   chmod 700 ~/.ssh
   ```

4. **Lấy nội dung Private Key để đưa lên GitHub:**
   ```bash
   cat ~/.ssh/id_ed25519_github
   ```
   *Sao chép toàn bộ nội dung xuất hiện (bao gồm cả dòng `-----BEGIN OPENSSH PRIVATE KEY-----` và `-----END OPENSSH PRIVATE KEY-----`).*

5. **Thêm các biến cấu hình vào GitHub Repository Secrets:**
   Vào repo GitHub của bạn `https://github.com/anbigbmt-alt/agent1.git` -> **Settings** -> **Secrets and variables** -> **Actions** -> Click **New repository secret**:
   - Tạo secret `VPS_HOST` với giá trị: `103.97.127.211`
   - Tạo secret `VPS_USER` với giá trị: `root`
   - Tạo secret `VPS_PORT` với giá trị: `2018`
   - Tạo secret `VPS_SSH_KEY` với giá trị: *(Dán toàn bộ nội dung Private Key bạn vừa sao chép ở bước trên vào đây)*

---

## BƯỚC 2: CÀI ĐẶT CÁC DEPENDENCY TRÊN VPS

Chạy lần lượt các lệnh sau trên VPS để chuẩn bị môi trường chạy GoClaw.

### A. Cài đặt Docker & Docker Compose
```bash
# Cập nhật danh sách gói phần mềm
sudo apt-get update && sudo apt-get upgrade -y

# Cài đặt các gói hỗ trợ tải qua HTTPS
sudo apt-get install -y ca-certificates curl gnupg

# Thêm khóa GPG chính thức của Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Thêm Docker repository vào APT sources
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Cài đặt Docker và Docker Compose CLI
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Khởi chạy và kích hoạt Docker khởi động cùng hệ thống
sudo systemctl enable docker
sudo systemctl start docker

# Kiểm tra cài đặt thành công:
docker --version
docker compose version
```

### B. Cài đặt Nginx & Certbot (Cấu hình SSL HTTPS)
```bash
sudo apt install -y nginx certbot python3-certbot-nginx
```

---

## BƯỚC 3: CẤU HÌNH REVERSE PROXY NGINX & SSL CHO DOMAIN `agent.aiwithsme.com`

Để truy cập GoClaw qua domain `agent.aiwithsme.com` với SSL (HTTPS), chúng ta cần cấu hình Nginx chuyển tiếp các kết nối HTTP/HTTPS và WebSockets về cổng chạy GoClaw (`18790`).

1. **Tạo file cấu hình Nginx cho domain:**
   ```bash
   nano /etc/nginx/sites-available/agent.aiwithsme.com
   ```

2. **Dán toàn bộ nội dung cấu hình sau vào file:**
   ```nginx
   server {
       listen 80;
       server_name agent.aiwithsme.com;

       # Proxy ngược về cổng mặc định của GoClaw (18790)
       location / {
           proxy_pass http://127.0.0.1:18790;
           
           # Thiết lập các HTTP header quan trọng
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;

           # Cấu hình WebSockets (Bắt buộc đối với GoClaw chat)
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection "upgrade";

           # Thời gian timeout chờ kết nối dài (để tránh ngắt kết nối stream AI)
           proxy_read_timeout 3600s;
           proxy_send_timeout 3600s;
       }
   }
   ```
   *(Nhấn `Ctrl + O` -> `Enter` để lưu, sau đó `Ctrl + X` để thoát nano)*

3. **Kích hoạt cấu hình và restart Nginx:**
   ```bash
   # Tạo liên kết biểu tượng kích hoạt site
   sudo ln -s /etc/nginx/sites-available/agent.aiwithsme.com /etc/nginx/sites-enabled/

   # Kiểm tra cú pháp xem file cấu hình có lỗi không
   sudo nginx -t

   # Nếu không có lỗi, restart Nginx
   sudo systemctl restart nginx
   ```

4. **Tạo chứng chỉ SSL Let's Encrypt tự động:**
   ```bash
   sudo certbot --nginx -d agent.aiwithsme.com --non-interactive --agree-tos -m anbigbmt@gmail.com
   ```
   *(Certbot sẽ tự động đăng ký SSL và tự động chèn các cấu hình HTTPS/SSL vào file `/etc/nginx/sites-available/agent.aiwithsme.com` cho bạn)*

---

## BƯỚC 4: KÍCH HOẠT DEPLOY LẦN ĐẦU & TỰ ĐỘNG HÓA CI/CD

Mọi cấu hình trên local của bạn đã hoàn tất. Để deploy lần đầu tiên, hãy commit và push code lên GitHub:

1. **Commit và Push code từ máy tính cá nhân của bạn:**
   ```bash
   git add .
   git commit -m "feat: setup github actions and deployment files for goclaw"
   git push origin main
   ```

2. **Kiểm tra trạng thái Deploy:**
   - Vào GitHub của bạn (`https://github.com/anbigbmt-alt/agent1.git`) -> Thẻ **Actions**
   - Bạn sẽ thấy Workflow `Deploy GoClaw to VPS` đang chạy.
   - Khi Workflow hoàn thành (tích xanh), hệ thống đã được deploy thành công lên VPS của bạn!

---

## HƯỚNG DẪN BẢO TRÌ & XEM LOG TRÊN VPS

Nếu bạn muốn kiểm tra trạng thái hoạt động của các dịch vụ hoặc gỡ lỗi trên VPS:

1. **Di chuyển vào thư mục code:**
   ```bash
   cd /root/goclaw
   ```

2. **Xem log trực tiếp của GoClaw:**
   ```bash
   docker compose logs goclaw -f --tail 100
   ```

3. **Xem log của Database (PostgreSQL / PGVector):**
   ```bash
   docker compose logs postgres -f --tail 100
   ```

4. **Dừng toàn bộ hệ thống:**
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.postgres.yml down
   ```

5. **Khởi động lại toàn bộ hệ thống:**
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.postgres.yml up -d
   ```
