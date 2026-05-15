
![](b3bd6f30-9050-446e-aa75-3af6319691a4.png)
# Обход блокировок VPN для российских сайтов через домашний сервер
## Проблема
Российские сайты (банки, госуслуги, маркетплейсы) блокируют трафик с IP датацентров/VPS. Даже с правилом `domain → direct` трафик выходит с IP сервера в датацентре — сайты его банят.
## Решение
Домашний сервер/ПК как SOCKS5-прокси для этих доменов. Домашний IP — residential, сайты его не блокируют.
```
Клиент → VPS (Xray) → SSH-туннель → Домашний сервер (SOCKS5) → интернет (bypass-домены)
                                          ↓
                                     Домашний IP
```
## Что нужно
- VPS с Xray
- Домашний сервер с Ubuntu/Debian
- SSH-доступ с домашнего сервера на VPS
## Настройка
### 1. Домашний сервер — SOCKS5 прокси
```bash
sudo apt install microsocks -y
sudo tee /etc/systemd/system/microsocks.service > /dev/null << 'EOF'
[Unit]
Description=MicroSOCKS Proxy
After=network.target
[Service]
Type=simple
ExecStart=/usr/bin/microsocks -i 0.0.0.0 -p 1080
Restart=always
RestartSec=3
User=nobody
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now microsocks
```
### 2. SSH-ключ
```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
ssh-copy-id root@<IP-твоего-VPS>
```
### 3. SSH reverse tunnel
```bash
sudo tee /etc/systemd/system/ssh-tunnel.service > /dev/null << 'EOF'
[Unit]
Description=SSH Tunnel to VPS
After=network.target microsocks.service
[Service]
Type=simple
ExecStart=/usr/bin/ssh -NT -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -o ExitOnForwardFailure=yes -R 2080:localhost:1080 root@<IP-твоего-VPS>
Restart=always
RestartSec=5
User=<username>
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now ssh-tunnel
```
Проверить на VPS:
```bash
ss -tlnp | grep 2080
```
### 4. Xray конфиг
```json
{
  "outbounds": [
    { "tag": "direct", "protocol": "freedom" },
    { "tag": "blocked", "protocol": "blackhole" },
    {
      "tag": "home-proxy",
      "protocol": "socks",
      "settings": {
        "servers": [{ "address": "127.0.0.1", "port": 2080 }]
      }
    }
  ],
  "routing": {
    "rules": [
      {
        "type": "field",
        "domain": [
          "sberbank.ru", "gosuslugi.ru", "wildberries.ru",
          "ozon.ru", "avito.ru", "vk.com", "yandex.ru"
        ],
        "outboundTag": "home-proxy"
      },
      {
        "type": "field",
        "ip": ["geoip:private"],
        "outboundTag": "direct"
      }
    ]
  }
}
```
Если 3X-UI перезаписывает конфиг — запусти Xray отдельно:
```bash
systemctl stop x-ui
sudo tee /etc/systemd/system/xray-direct.service > /dev/null << 'EOF'
[Unit]
Description=Xray Direct Service
After=network.target
[Service]
Type=simple
ExecStart=/usr/local/x-ui/bin/xray-linux-amd64 run -config /usr/local/x-ui/bin/config.json
Restart=always
RestartSec=3
[Install]
WantedBy=multi-user.target
EOF
chattr +i /usr/local/x-ui/bin/config.json
systemctl daemon-reload
systemctl enable --now xray-direct
```
### 5. Проверка
```bash
curl -x socks5://127.0.0.1:2080 https://ipinfo.io/ip
# Должен показать IP домашнего сервера
```
