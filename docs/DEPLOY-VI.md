# Hướng dẫn triển khai máy chủ SUCPRO 5G BONDING

## 1. Chuẩn bị
- VPS Ubuntu 24.04, khuyến nghị tối thiểu 2 vCPU / 4 GB RAM cho thử nghiệm.
- IP công khai; mở TCP 80, 443 và UDP 9000–9099.
- Tên miền trỏ A record về IP VPS nếu muốn HTTPS tự động.
- Cài Docker Engine và Docker Compose plugin theo hướng dẫn chính thức của Docker.

## 2. Đưa mã nguồn lên GitHub
Giải nén ZIP, tải toàn bộ nội dung thư mục `SUCPRO-5G-BONDING-Server-v0.1.0` lên một repository mới. Không tải riêng thư mục `docs`.

## 3. Cấu hình
Trên VPS:
```bash
cd server
cp .env.example .env
```
Tạo ADMIN_TOKEN mạnh:
```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(32))'
```
Dán giá trị vào `ADMIN_TOKEN` trong `.env`. Đặt `RATONET_DOMAIN` thành tên miền của bạn. Không chia sẻ file `.env` hoặc ADMIN_TOKEN công khai.

## 4. Chạy
Không có tên miền/HTTPS:
```bash
docker compose up -d --build
```
Có tên miền đã trỏ đúng IP:
```bash
docker compose --profile https up -d --build
```
Dashboard/API nội bộ mặc định ở cổng 8000; production dùng Caddy reverse proxy HTTPS theo cấu hình upstream.

## 5. Trạng thái SRTLA
Trong `.env.example`, SRTLA đang tắt mặc định. Chỉ bật `SRTLA_ENABLED=true` sau khi cài đúng `srtla_rec` tương thích vào image/container và cấu hình `SRTLA_BINARY_PATH` nếu cần. Field Agent cũng cần `srtla_send`. ZIP này không kèm hai binary đó; không thể xác nhận bonding nếu chưa cài chúng.

## 6. Kiểm tra
- Kiểm tra dashboard HTTPS.
- Tạo streamer thử nghiệm và xác nhận heartbeat.
- Chỉ sau khi có SRTLA sender/receiver mới thử nhận luồng.
- Kiểm tra RTMP relay tới kênh thử nghiệm riêng.
- Thử rút từng mạng riêng biệt và quan sát bitrate, packet loss, thời gian gián đoạn.

## 7. Cảnh báo
Không đưa API key, stream key, mật khẩu hoặc ADMIN_TOKEN vào GitHub. Không mở cổng quản trị không cần thiết. Đổi token mặc định và sao lưu `server/data` trước khi nâng cấp.
