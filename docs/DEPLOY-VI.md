# Hướng dẫn triển khai SUCPRO 5G BONDING Server

## 1. Chuẩn bị VPS

- Ubuntu 24.04, khuyến nghị tối thiểu 2 vCPU / 4 GB RAM cho thử nghiệm.
- IP công khai.
- Mở TCP 80 và 443 cho dashboard HTTPS.
- Mở UDP 9000–9099 cho SRTLA/SRT media.
- Cài Docker Engine và Docker Compose plugin.
- Nếu dùng HTTPS tự động, tạo DNS A record trỏ tên miền về IP VPS.

## 2. Đưa mã nguồn lên GitHub

Tải toàn bộ nội dung ZIP dự án lên repository server, giữ nguyên thư mục `server/`, `docs/` và mã nguồn `server/srtla/`. Không bỏ `server/srtla/LICENSE`.

## 3. Tạo cấu hình riêng trên VPS

```bash
cd SUCPRO-5G-BONDING-main/server
cp .env.example .env
```

Tạo ADMIN_TOKEN ngẫu nhiên:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(32))'
```

Dán token vào `ADMIN_TOKEN` trong `.env`; sửa `RATONET_DOMAIN` thành tên miền thực tế. Không tải `.env` lên GitHub và không gửi API key/ADMIN_TOKEN cho người khác.

## 4. Build và chạy

Không có tên miền/HTTPS (chỉ dùng kiểm tra trong mạng tin cậy):

```bash
docker compose up -d --build
```

Có tên miền đã trỏ đúng IP:

```bash
docker compose --profile https up -d --build
```

Kiểm tra:

```bash
docker compose ps
docker compose logs --tail=100 ratonet
docker compose exec ratonet which srtla_rec
docker compose exec ratonet srtla_rec -v
```

`which srtla_rec` phải trả về `/usr/local/bin/srtla_rec`. Lệnh `srtla_rec -v` phải in phiên bản rồi thoát.

## 5. Mở firewall UDP

Ví dụ với UFW:

```bash
sudo ufw allow 9000:9099/udp
sudo ufw status
```

Cũng phải mở UDP 9000–9099 trong firewall/security group của nhà cung cấp VPS. Docker publish port không tự mở firewall bên ngoài.

## 6. Chuẩn bị streamer

1. Tạo tài khoản streamer qua dashboard/API.
2. Admin phải duyệt tài khoản và bật quyền video (approved_by_admin).
3. Cấu hình ít nhất một đích RTMP/RTMPS trong phần Destinations nếu muốn relay ra YouTube/Facebook.
4. Lấy API key của streamer. Chỉ dùng qua HTTPS và không đưa key vào ảnh chụp/log công khai.

## 7. Mở phiên SRTLA cho Android

Gọi API bằng API key của streamer đã được admin duyệt:

```bash
curl -X POST "https://your-domain.example/api/me/bonding/session" \
  -H "Authorization: Bearer YOUR_STREAMER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"transport":"srtla","local_listen_port":6000}'
```

Response trả về:
- `srtla_host`: hostname server.
- `srtla_port`: UDP port để nhập vào ứng dụng Android.
- `local_listen_port`: cổng SRT local trên Android (mặc định 6000).
- `srt_passphrase`: passphrase của luồng SRT.
- `local_srt_url`: URL để ứng dụng phát SRT gửi vào localhost của Android.

Trong Android Bond Bunny/SUCPRO sender:
- SRTLA Host = `srtla_host`.
- SRTLA Port = `srtla_port`.
- Local Listen Port = `local_listen_port`.

Ứng dụng tạo luồng SRT phải gửi đến `local_srt_url`. Android sender chỉ chuyển tiếp SRT qua SRTLA; nó không tự biến camera thành encoder nếu ứng dụng camera/encoder chưa gửi SRT vào cổng local.

Dừng phiên:

```bash
curl -X DELETE "https://your-domain.example/api/me/bonding/session" \
  -H "Authorization: Bearer YOUR_STREAMER_API_KEY"
```

## 8. Kiểm tra

- Kiểm tra dashboard/API qua HTTPS.
- Kiểm tra container có `srtla_rec`.
- Tạo phiên bằng API và xác nhận trả `transport: srtla`.
- Kiểm tra cổng UDP được cấp nằm trong 9001, 9005, 9009... 9097.
- Gửi SRT đến local SRT URL trên Android.
- Kiểm tra log FFmpeg và đầu ra RTMP trên kênh thử nghiệm riêng.
- Thử mất từng đường mạng riêng lẻ và quan sát bitrate, packet loss, thời gian gián đoạn.

## 9. Giới hạn và an toàn

- Receiver `srtla_rec` trong nguồn upstream được ghi rõ là unsupported/no longer under development và SRTLA không có xác thực/mã hóa riêng. Passphrase SRT mã hóa media ở lớp SRT, nhưng không biến giao thức SRTLA thành cổng đã xác thực.
- Không coi hệ thống là production-ready cho đến khi test trên VPS và nhiều mạng thật.
- Không commit `.env`, API key, stream key hoặc ADMIN_TOKEN.
- Sao lưu `server/data` trước khi nâng cấp.
