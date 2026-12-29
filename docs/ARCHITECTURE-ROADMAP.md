# Kiến trúc và lộ trình triển khai

## Giai đoạn 1 — Server foundation (gói này)
- RatoNet dashboard/API, quản lý streamer và telemetry.
- SRT/SRTLA receiver integration hooks.
- RTMP relay do FFmpeg quản lý theo cấu hình upstream.
- VPS deployment.

## Giai đoạn 2 — Android client (chưa có trong gói này)
Cần triển khai native Android transport:
1. Kiểm tra khả năng giữ đồng thời Network Wi-Fi và Cellular bằng Android `ConnectivityManager` / `Network`.
2. Xác định rõ hai network có địa chỉ nguồn và route độc lập.
3. Tích hợp SRTLA sender native hoặc binary Android được build và kiểm thử cho ABI thiết bị.
4. Gửi SRT tới localhost qua sender và bonding qua hai network.
5. Quản lý quyền, foreground service, lifecycle, reconnect và log.
6. Không giả định hai SIM cùng hoạt động chỉ vì máy có hai SIM.

## Giai đoạn 3 — Tích hợp SUCPRO Live
- Giữ camera, encoder H.264/H.265 và AAC hiện tại.
- Thêm chế độ xuất SRT/SRTLA qua bonding client.
- Server nhận SRTLA và chuyển tiếp RTMP/RTMPS.
- Giữ chế độ RTMP trực tiếp hiện tại làm fallback.

## Giai đoạn 4 — iOS
iOS cần Network Extension entitlement / provisioning phù hợp; khả năng đồng thời nhiều đường mạng và phân phối app phải được xác minh trên thiết bị thật. Không cam kết chỉ bằng Apple ID miễn phí.

## Tiêu chí nghiệm thu
- Một đường mạng: stream ổn định.
- Hai đường mạng: xác nhận lưu lượng thực sự đi qua cả hai interface.
- Mất Wi-Fi: stream phục hồi/duy trì theo mục tiêu đã định.
- Mất cellular: tương tự.
- Thời gian gián đoạn, bitrate, packet loss và CPU được ghi lại.
- RTMP ingest YouTube/Facebook hoạt động trong ít nhất một phiên test dài.
