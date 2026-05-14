# Viber QoS Tester — Android

Phiên bản Android của Viber QoS Tester. Đo chất lượng dịch vụ Viber từ thiết bị di động — cùng metric với phiên bản Windows nhưng có thêm tính năng đặc thù di động.

## Tính năng

### Test metrics (giống bản Windows)
- **ICMP Ping** — latency, jitter, packet loss
- **DNS resolution** — thời gian resolve domain → IP
- **TCP + TLS handshake** — thời gian thiết lập kết nối an toàn
- **HTTP** — TTFB và throughput (tùy chọn)

### Tính năng đặc thù Android
- ✅ **DNS server selectable** — chọn DNS từ presets (Google, Cloudflare, Quad9, OpenDNS) hoặc nhập tùy chỉnh
- ✅ **DNS Override toàn hệ thống** — qua VPN local, không cần root
- ✅ **IP Version filter** — IPv4 only / IPv6 only / Both
- ✅ **Mở Settings → Private DNS** thẳng từ app để chỉnh tay
- ✅ **Continuous monitoring** với interval tùy chỉnh
- ✅ **Export CSV** ra app-private storage (Files app truy cập được)

## Yêu cầu

- **Android 7.0 (API 24) trở lên** — bao phủ ~99% thiết bị
- Không cần root
- Không cần permission gì đặc biệt khác ngoài Internet và Foreground Service

## Build

### Cần có
- **Android Studio** (Hedgehog 2023.1.1+) HOẶC
- **Gradle 8.2+** với JDK 17

### Cách build APK debug
```bash
cd viber_qos_android
./gradlew assembleDebug
# APK sẽ ở: app/build/outputs/apk/debug/app-debug.apk
```

### Cài lên thiết bị
```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Kiến trúc

```
app/src/main/java/com/mobifone/viberqos/
├── MainActivity.kt              ← Entry point + Compose UI
├── data/
│   ├── Config.kt                ← Endpoints, thresholds, DNS presets
│   └── Models.kt                ← Data classes cho test results
├── core/
│   ├── PingTest.kt              ← /system/bin/ping (no root)
│   ├── DnsTest.kt               ← System DNS + custom DNS qua dnsjava
│   ├── TcpTest.kt               ← TCP+TLS handshake, IP version filter
│   ├── HttpTest.kt              ← HTTP GET, TTFB, throughput
│   ├── TestRunner.kt            ← Orchestrator + grading
│   └── TestLogger.kt            ← CSV export
├── ui/
│   └── MainViewModel.kt         ← State management
└── vpn/
    └── DnsVpnService.kt         ← VPN-based DNS override
```

## DNS Override hoạt động thế nào?

Android KHÔNG cho app non-root đặt DNS hệ thống trực tiếp. App này dùng 2 cách:

**Cách 1 — DNS cho test thôi (default, đơn giản):**
Khi user chọn DNS server trong app, các test (DNS, TLS) sẽ resolve qua DNS server đó. App Viber thật vẫn dùng DNS hệ thống. Đây là use case chính cho đo lường QoS.

**Cách 2 — DNS toàn hệ thống (qua VPN local):**
Khi user bấm "Bật DNS toàn HT", app tạo 1 local VPN service:
- VPN không route traffic thật ra ngoài (không proxy)
- Chỉ đăng ký DNS server với hệ thống Android qua `addDnsServer()`
- Mọi app (kể cả Viber) khi gọi DNS sẽ dùng DNS này
- Có notification thường trực để user biết VPN đang chạy

**Cách 3 — Private DNS (DoT, Android 9+):**
App mở Settings → Private DNS cho user tự nhập (ví dụ `dns.google`, `1dot1dot1dot1.cloudflare-dns.com`). Cách này chính chủ Google, ổn định nhất nhưng cần user tự thao tác.

## IP Version filter

Filter áp dụng cho mỗi loại test:

| Test | IPv4 only | IPv6 only | Both |
|---|---|---|---|
| Ping | `ping -4 host` | `ping -6 host` | `ping host` |
| DNS | Chỉ query A | Chỉ query AAAA | A trước, AAAA fallback |
| TCP/TLS | Resolve A trước rồi connect | Resolve AAAA rồi connect | Mặc định JVM chọn |
| HTTP | `preferIPv4Stack=true` | `preferIPv6Addresses=true` | Mặc định |

## Lưu ý quan trọng

1. **VPN không phải VPN thật.** Đây là Local VPN — chỉ để inject DNS, không proxy traffic. App khác vẫn dùng kết nối mạng bình thường.

2. **Battery impact.** Continuous mode sẽ tốn pin nếu interval quá ngắn. Khuyến nghị ≥60s cho monitoring dài hạn.

3. **DNS over HTTPS / Private DNS đã bật:** Nếu user đang dùng Private DNS (Cloudflare DoH chẳng hạn), DNS override qua VPN của app NÀY có thể không có hiệu lực — Android ưu tiên Private DNS. Tắt Private DNS trước khi test.

4. **IPv6 endpoint:** Một số Viber endpoint có thể chưa có AAAA record. Khi chọn "IPv6 only", các test này sẽ fail với lý do "No IPv6 found" — đó là dữ liệu hợp lệ (cho thấy Viber chưa dual-stack endpoint đó).

5. **Quyền VPN:** Lần đầu bật DNS Override, Android sẽ hỏi user xác nhận. Đây là dialog hệ thống, không bypass được.

## Hướng mở rộng

- **Đo qua nhiều SIM/APN khác nhau** — dùng `SubscriptionManager` để bind socket vào subscription cụ thể
- **Đo theo kết nối Wi-Fi vs Mobile data** — bind socket vào `Network` từ `ConnectivityManager`
- **Push log lên server tập trung** — thay vì CSV local
- **Tích hợp Viber Bot API** — đo round-trip message thật qua bot

## Khác biệt với bản Windows

| Tính năng | Windows | Android |
|---|---|---|
| Ping/DNS/TLS/HTTP | ✅ | ✅ |
| Custom DNS cho test | Không hỗ trợ trong UI | ✅ |
| Đặt DNS hệ thống | Không (cần admin) | ✅ (qua VPN local) |
| IPv4/IPv6 filter | Không | ✅ |
| Network type detection | Không cần | Có thể mở rộng (Wi-Fi vs Cellular) |
| Continuous monitoring | ✅ | ✅ (foreground service) |
| Export CSV | ✅ | ✅ |
