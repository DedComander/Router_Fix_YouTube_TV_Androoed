# Обход блокировки YouTube на роутере (Zapret / nfqws) — пошаговая инструкция

Проверенная схема (Xiaomi AX3000E / OpenWrt 18.06 / ARMv7 / Qualcomm NSS ECM).

Принцип:
- nfqws перехватывает только **TCP 443** и только домены YouTube (по hostlist).
- **Два профиля десинка** (через `--new`):
  1. `*.googleapis.com` (мобильный API YouTube) → `split-pos=host+3` (рвёт слово `youtube` в SNI);
  2. `youtube.com` / `googlevideo.com` / `ytimg.com` и пр. → `split-pos=1,midsld`.
- **UDP/QUIC не трогаем** — видео идёт по QUIC (UDP 443), он не блокируется, а фейковый UDP его ломает.
- Всё обратимо: убрали правила + cron → блокировка вернулась как была.

> Почему два профиля: ТВ (Cobalt) ходит за API на `www.youtube.com` (пробивается `midsld`),
> а мобильное приложение — на `youtubei.googleapis.com`. DPI блокирует его по слову
> `youtube` в SNI, а `midsld` режет по `googleapis` (`youtubei.googl|eapis.com`) и оставляет
> `youtube` целым. Разрез `host+3` даёт `you|tubei.googleapis.com` — ключевое слово рвётся.

---

## 1. Что нужно

- Роутер с доступом **root по SSH** (OpenWrt / XiaoQiang / Padavan / Entware).
- Проверить архитектуру и firewall:
  ```sh
  uname -m            # armv7l / aarch64 / mips / mipsel / x86_64
  which iptables nft  # обычно iptables; в новых OpenWrt (fw4) — nftables
  ```

---

## 2. Скачать Zapret (nfqws)

Из релизов Zapret (bol-van/zapret, папка `binaries/`) — **один файл `nfqws`** под архитектуру:

| `uname -m` | сборка |
|---|---|
| `armv7l` | `linux-arm` |
| `aarch64` | `linux-arm64` |
| `mips` | `linux-mips` |
| `mipsel` | `linux-mipsel` |
| `x86_64` | `linux-x86_64` |

Плюс эталонный fake-файл: `files/fake/tls_clienthello_www.google.com.bin`.

---

## 3. Загрузить на роутер

```sh
mkdir -p /opt/zapret/fake
# с ПК:
scp nfqws root@192.168.1.1:/opt/zapret/
scp tls_clienthello_www.google.com.bin root@192.168.1.1:/opt/zapret/fake/tls_google.bin
# или через HTTP с ПК:
cd /opt/zapret
wget -O nfqws http://192.168.1.100:8000/nfqws
wget -O fake/tls_google.bin http://192.168.1.100:8000/tls_clienthello_www.google.com.bin
chmod +x nfqws
```

---

## 4. hostlist'ы (только YouTube): два файла

`/opt/zapret/hostlist.txt` — общий профиль (`1,midsld`):
```
youtube.com
youtu.be
youtube-nocookie.com
ytimg.com
googlevideo.com
ggpht.com
googleusercontent.com
gvt1.com
gstatic.com
```

`/opt/zapret/hostlist_api.txt` — API-профиль (`host+3`):
```
youtubei.googleapis.com
youtube.googleapis.com
googleapis.com
```

> Важно: `googleapis.com` НЕ должен оставаться в общем списке, иначе он перехватится
> первым профилем с `midsld`. API-профиль запускается **первым**.

---

## 5. Отключить аппаратный offload / ECM

Пока трафик идёт через fast-path, nfqws **не видит** ClientHello.

Обычный OpenWrt:
```sh
uci set firewall.@defaults[0].flow_offloading='0'
uci set firewall.@defaults[0].flow_offloading_hw='0'
uci commit firewall
/etc/init.d/firewall restart
```
Qualcomm NSS (XiaoQiang и аналоги) — дополнительно:
```sh
[ -e /sys/kernel/debug/ecm/front_end_ipv4_stop ] && echo 1 > /sys/kernel/debug/ecm/front_end_ipv4_stop
```
Нет файла → платформа не Qualcomm NSS, пункт пропускаем.

---

## 6. Скрипт `/opt/zapret/start.sh`

```sh
#!/bin/sh
BIN=/opt/zapret/nfqws
LIST=/opt/zapret/hostlist.txt
LIST_API=/opt/zapret/hostlist_api.txt
PID=/var/run/nfqws.pid
FAKE=/opt/zapret/fake/tls_google.bin
ECM=/sys/kernel/debug/ecm/front_end_ipv4_stop
LOCK=/var/run/zapret_start.lock

# защита от гонки (mkdir атомарен; устаревший lock снимается по PID)
if ! mkdir "$LOCK" 2>/dev/null; then
  opid=$(cat "$LOCK/pid" 2>/dev/null)
  if [ -n "$opid" ] && kill -0 "$opid" 2>/dev/null; then exit 0; fi
  rm -rf "$LOCK"; mkdir "$LOCK" 2>/dev/null || exit 0
fi
echo $$ > "$LOCK/pid"
trap 'rm -rf "$LOCK" 2>/dev/null' EXIT INT TERM

# 1) выключить fast-path/ECM
[ -w "$ECM" ] && echo 1 > "$ECM"

# 2) nfqws — TCP 443, два профиля. API-профиль ПЕРВЫМ (host+3 рвёт "youtube").
if ! pgrep -f "$BIN --qnum=200" >/dev/null 2>&1; then
  "$BIN" --qnum=200 \
      --filter-tcp=443 --hostlist="$LIST_API" \
      --dpi-desync=fake,multidisorder --dpi-desync-split-pos=host+3 \
      --dpi-desync-fake-tls=@"$FAKE" --dpi-desync-ttl=5 \
      --new \
      --filter-tcp=443 --hostlist="$LIST" \
      --dpi-desync=fake,multidisorder --dpi-desync-split-pos=1,midsld \
      --dpi-desync-fake-tls=@"$FAKE" --dpi-desync-ttl=5 \
      --daemon --pidfile="$PID" >/dev/null 2>&1
fi

# 3) правила NFQUEUE
iptables -t mangle -C PREROUTING -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass 2>/dev/null || \
  iptables -t mangle -I PREROUTING -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass
iptables -t mangle -C OUTPUT -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass 2>/dev/null || \
  iptables -t mangle -I OUTPUT -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass

# 4) UDP 443 (QUIC) НЕ в очередь
iptables -t mangle -D PREROUTING -p udp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass 2>/dev/null
iptables -t mangle -D OUTPUT     -p udp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass 2>/dev/null

exit 0
```
```sh
chmod +x /opt/zapret/start.sh
sh -n /opt/zapret/start.sh && echo SYNTAX_OK
```

---

## 7. Первый запуск и проверка

```sh
/opt/zapret/start.sh
ps w | grep '[n]fqws'
# в cmdline должно быть видно: --split-pos=host+3 ... --new ... --split-pos=1,midsld
iptables -t mangle -S PREROUTING | grep NFQUEUE
iptables -t mangle -S OUTPUT | grep NFQUEUE
```
С клиента в LAN (ПК/телефон):
```sh
curl -sk -o /dev/null -w '%{http_code}\n' --max-time 8 https://www.youtube.com/
curl -sk -o /dev/null -w '%{http_code}\n' --max-time 8 https://youtubei.googleapis.com/
```
Ожидается `200` (или `404` — тоже признак, что TLS/HTTP прошли).

---

## 8. Автозапуск (cron)

```sh
echo '@reboot /opt/zapret/start.sh' >> /etc/crontabs/root
echo '*/5 * * * * /opt/zapret/start.sh' >> /etc/crontabs/root
/etc/init.d/cron restart
```

---

## 9. Адаптация под другие платформы

- **nftables (новые OpenWrt fw4):**
  ```sh
  nft add table inet zapret
  nft 'add chain inet zapret prerouting { type filter hook prerouting priority mangle; }'
  nft add rule inet zapret prerouting tcp dport 443 queue num 200 bypass
  nft 'add chain inet zapret output { type filter hook output priority mangle; }'
  nft add rule inet zapret output tcp dport 443 queue num 200 bypass
  ```
- **MediaTek/Broadcom:** пункт про `front_end_ipv4_stop` пропускаем, хватает `flow_offloading=0`.
- **busybox:** нет `bash`, `flock`, `nohup`; `sleep` целочисленный — скрипт под ash.
- **Другой DPI/регион:** если `ttl=5` не работает — подбирайте `--dpi-desync-ttl` (3–8) или добавьте `--dpi-desync-fooling=md5sig,badseq`.
- **Нет `host`/`midsld` в вашей версии nfqws:** проверьте `nfqws --help` (маркеры `method,host,endhost,sld,endsld,midsld,sniext`).

---

## 10. Обратимость (полное отключение)

```sh
for p in $(ps w | awk '$5 ~ /nfq[w]s/ {print $1}'); do kill -9 $p; done
iptables -t mangle -D PREROUTING -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass
iptables -t mangle -D OUTPUT     -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass
sed -i '/zapret\/start.sh/d' /etc/crontabs/root
/etc/init.d/cron restart
echo 0 > /sys/kernel/debug/ecm/front_end_ipv4_stop 2>/dev/null
```

---

## 11. Диагностика (типовые проблемы)

- **`curl` = `000`, без nfqws тоже `000`** → включён offload/ECM. Раздел 5.
- **Правило есть, но `saw=0` в `--debug=1`** → трафик идёт fast-path'ом; offload не выключен.
- **Главная/превью грузятся, видео «крутится»** → UDP 443 в NFQUEUE или fake-UDP без fake-QUIC. Уберите все UDP-правила (раздел 6 п.4).
- **На ТВ работает, на телефонах нет** → приложение ходит на `youtubei.googleapis.com`. Проверьте, что он в `hostlist_api.txt`, разрезан `host+3` и API-профиль идёт первым.
- **`nfq_create_queue(): Operation not permitted`** → очередь занята старым процессом:
  ```sh
  for p in $(ps w | awk '$5 ~ /nfq[w]s/ {print $1}'); do kill -9 $p; done
  ```
- **Смотреть, к чему реально подключается клиент:** на роутере
  ```sh
  cat /proc/net/nf_conntrack | grep 'src=192.168.1.x' | grep 'dport=443'
  ```
  Если видно «отправлено много пакетов, в ответ 1 пакет 60 байт» — это заблокированный SNI.
- **Проверить, что SNI виден и режется:** запустить с `--debug=1 ... >/tmp/nfq.log 2>&1`, смотреть `discovered hostname` / `sending ... part`.
