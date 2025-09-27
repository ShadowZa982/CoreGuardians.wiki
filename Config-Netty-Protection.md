### Netty IP Protector Configuration Guide

_This configuration file controls how the Netty IP Protector plugin handles proxies, IP restrictions, and connection protection. Below is a detailed explanation of each option._

```
# =============================
# Netty IP Protector Config
# =============================

# Loại proxy forwarding: none | bungee | velocity
proxy-type: "none"

# Danh sách IP proxy được phép
allowed-proxies: []

# Nếu true thì chỉ cho phép kết nối qua proxy
require-proxy: false

# Có bật forwarding chuỗi username\0ip\0uuid không
forwarding-enabled: false

# Có bật xác minh chữ ký HMAC-SHA256 (Velocity modern forwarding)
validate-signature: false
signature-secret: ""

# API key IPQualityScore (để kiểm tra VPN/Proxy/Bot)
ipqualityscore-key: "YOUR_API_KEY_HERE"

# Giới hạn độ dài handshake packet (bytes)
max-handshake-length: 2048

# Giới hạn số kết nối global đang mở
max-global-connections: 200

# Giới hạn số kết nối song song của 1 IP
max-simultaneous-per-ip: 5

# Thời gian tính cửa sổ handshake spam (ms)
handshake-window-ms: 10000

# Số lần handshake tối đa trong cửa sổ
handshake-max-per-window: 5

# Thời gian tính số lần connect fail (s)
attempt-window-seconds: 60

# Giới hạn số lần connect fail
attempt-limit: 10

# Điểm reputation vượt ngưỡng sẽ auto-ban
auto-ban-threshold: 10

# Số ngày auto-ban
auto-ban-days: 7

# Có bắt buộc socket IP == forwarded IP không
require-sock-forward-equal: false

# Chu kỳ lưu điểm reputation xuống file (s)
reputation-save-interval-sec: 60

# Danh sách IP whitelist (bỏ qua check)
whitelist: []

# Danh sách IP blacklist (chặn ngay)
blacklist: []
```

***


### 1. Proxy Settings

**proxy-type**

Type of proxy forwarding the server should use. Options:

- none — No proxy forwarding.
- bungee — For BungeeCord proxy.
- velocity — For Velocity proxy.
- proxy-type: "none"

**allowed-proxies**

- List of IP addresses allowed as proxies. Example:

- allowed-proxies: ["192.168.1.1", "10.0.0.5"]

**require-proxy**

- If true, only connections via allowed proxies are accepted. Default: false.

**forwarding-enabled**

- Enable forwarding of the username, IP, and UUID chain (username\0ip\0uuid). Default: false.

**validate-signature**

- Enable HMAC-SHA256 signature verification (for Velocity modern forwarding). Default: false.

- signature-secret: "YOUR_SECRET_HERE"

### 2. VPN/Proxy/Bot Detection

**ipqualityscore-key**

- API key for IPQualityScore to detect VPNs, proxies, and bots. Example:

- ipqualityscore-key: "YOUR_API_KEY_HERE"

### 3. Connection Limits

**max-handshake-length**

- Maximum handshake packet length in bytes. Default: 2048.

**max-global-connections**

- Maximum total connections allowed simultaneously on the server. Default: 200.

**max-simultaneous-per-ip**

- Maximum number of concurrent connections per IP. Default: 5.

### 4. Handshake & Attempt Settings

**handshake-window-ms**

- Time window in milliseconds to track handshake spam. Default: 10000 (10 seconds).

**handshake-max-per-window**

- Maximum handshake attempts allowed within the handshake-window-ms. Default: 5.

**attempt-window-seconds**

- Time window in seconds for counting failed connection attempts. Default: 60.

**attempt-limit**

- Maximum failed connection attempts allowed within the attempt window. Default: 10.

### 5. Auto-Ban & Reputation

**auto-ban-threshold**

- Reputation score threshold that triggers auto-ban. Default: 10.

**auto-ban-days**

- Number of days to ban the IP automatically. Default: 7.

**require-sock-forward-equal**

- If true, the socket IP must match the forwarded IP. Default: false.

**reputation-save-interval-sec**

- Interval in seconds for saving reputation points to file. Default: 60.

### 6. Whitelist and Blacklist

**whitelist**

- List of IPs that are always allowed, bypassing all checks. Example:

- whitelist: ["127.0.0.1", "192.168.1.100"]


**blacklist**

- List of IPs that are immediately blocked. Example:

- blacklist: ["203.0.113.5", "198.51.100.20"]

Tips
> Always keep a backup of your configuration file before making changes.

> Start with default values and adjust gradually to avoid accidentally blocking legitimate players.

> Use allowed-proxies carefully — only trusted proxy IPs should be listed.

> Regularly monitor auto-ban logs to ensure legitimate players are not mistakenly banned.
