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
      --dpi-desync-fooling=badseq,md5sig \
      --new \
      --filter-tcp=443 --hostlist="$LIST" \
      --dpi-desync=fake,multidisorder --dpi-desync-split-pos=1,midsld \
      --dpi-desync-fake-tls=@"$FAKE" --dpi-desync-ttl=5 \
      --dpi-desync-fooling=badseq,md5sig \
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


---

## 12. Как это было выяснено на реальном роутере (диагноз + доказательства)

**Симптомы.** Блокировка YouTube стабильная: 12/12 запросов без обхода падают, `www.google.com` = `200`.
Тот же IP с SNI `www.google.com` → OK, с SNI `www.youtube.com` → таймаут ⇒ блокировка по **SNI (имени в ClientHello),
не по IP**. **QUIC (UDP 443) к YouTube проходит.** ТВ (Cobalt, webOS) видит главную и превью, но без обхода видео
не грузится; телефоны «сложнее», чем ТВ.

**Платформа.** Xiaomi AX3000E, прошивка OpenWrt 18.06 «XiaoQiang», ARMv7, root по SSH (`root`, порт 22).
Оффлоад — **Qualcomm NSS ECM** (`qca-nss-ecm`, `ecm_nss_ipv4`), рычаг `/sys/kernel/debug/ecm/front_end_ipv4_stop`
(1 = offload остановлен). Постоянный SSH-патч в `/etc/crontabs/patches/ssh_patch.sh`, восстановление через cron.
В busybox 1.25: нет `bash`, `flock`, `nohup`, `nslookup`, `tcpdump`, `mtr`, `killall`, `pidof`; `sleep` только целые;
`killall`/`pidof` не работают; процессы убивать `ps w | awk '$5 ~ /nfq[w]s/ {print $1}'`. Роутер-сборка iptables
имеет `mangle`, но **нет `filter POSTROUTING`**; `ip6tables` есть, но глобального IPv6 нет.

**Что развенчано.**
- `blockcheck.sh` не использовался: нет bash, `opkg` сломан, зеркало OpenWrt недоступно; проверка по **телу ответа**
  (`youtube`), а не только по успешному TLS-хендшейку.
- `uci set firewall.@defaults[0].flow_offloading/flow_offloading_hw=0` — в этой прошивке **не влияет**
  (firewall генерится `firewall_cpp.sh` + `firewall.d/qca-nss-ecm`); аппаратный fast-path отключается через
  `front_end_ipv4_stop`, а не `kmod-ecm` blacklist. Реальная причина «правила есть, пакеты мимо» — offload, а не DPI.
- Исчезающее правило OUTPUT / `saw=0` — артефакты собственного cleanup и **отсутствия `--debug=1`**, не «сопротивление
  среды». После мониторинга (ECM + правила + nfqws стабильны; `pgrep` + `mkdir`-lock уже закрывают гонку
  крон-перезапуска каждые 5 минут) дополнительно защищаемся lock'ом.
- **Локальные** тесты с самого роутера флапают (3–6 из 8); **транзитный** путь (LAN-клиенты, как ТВ/телефоны) —
  5/5 и 10/10. Результаты локальных curl на роутере можно игнорировать.
- **IPv6** не при чём: только link-local + ULA `fd00::`, глобального IPv6 нет; ТВ и телефоны в Wi-Fi, IPv4;
  их трафик реально проходит через NFQUEUE (счётчики `mangle PREROUTING` растут).
- Отдельные `rrN---…googlevideo.com` иногда недоступны **не из-за DPI/SNI**, а потому что конкретный GGC-IP мёртв
  (не отвечает даже на ping); плеер обходит такие хосты. Отдельные `173.194.x`/`178.66.83.x` показывают транзиентные
  падения. Conntrack-сигнатура блокировки: телефон отправил много пакетов, в ответ **1 пакет 60 байт** и обрыв.
- **UDP fake-QUIC** (`--dpi-desync=fake` для UDP без fake-QUIC) **ломает видео**; QUIC к YouTube не блокируется,
  его не надо десинкать. Не ставить UDP 443 в очередь.

**Почему `midsld` не пробивает `youtubei`.** Для `www.youtube.com` SLD=`youtube`, `midsld` режет `www.you|tube.com`
(рвёт `youtube`). Для `youtubei.googleapis.com` SLD=`googleapis`, `midsld` режет `youtubei.googl|eapis.com`,
а `youtube` в начале SNI остаётся целым. DPI блокирует `youtubei` по ключевому слову `youtube`, но `www.googleapis.com`,
`play.googleapis.com`, `www.google.com`, `www.gstatic.com` (без `youtube*`) проходят. `youtubei` = InnerTube API
(лента/поиск/комментарии/воспроизведение); `youtube.googleapis.com`, `googleapis.com`, `gstatic.com`, `googleusercontent`
также нужны. ТВ (Cobalt) за API ходит на `www.youtube.com`, поэтому ТВ при только `midsld` работает, а телефоны — нет.

**Что сработало для `youtubei`.** Маркеры разреза nfqws v72:
`method, host, endhost, sld, endsld, midsld, sniext`, `marker+N`, `marker-N`. Проверено `host+1/2/3/4`, `sniext`,
`multidisorder`, `fake,multidisorder`, `fake-tls=tls_google.bin`, TTL, `fakedsplit`, `midsld`, `hostfakesplit`:
- `--dpi-desync-split-pos=host+3` → `you|tubei.googleapis.com`, `fake,multidisorder`, `fake-tls`, `ttl=5` — **4/4**
  (также `host+1`, `host+2`, `host+4`, `sniext`, `multidisorder` без fake — 4/4);
- `midsld`, `midsld`+fake, `hostfakesplit` — 0/4; `host+N` для остальных доменов безвредно, но один общий профиль
  не подходит: лишние разрезы ломают `www.youtube.com`.
Поэтому **два профиля** через `--new`. Профиль для `*.googleapis.com` идёт **первым**, иначе `midsld` перехватит;
`googleapis.com` не должен оставаться в общем hostlist. Hostlist-записи — домены/поддомены, не IP.

**Fake + TTL + fooling + порядок.** `fake` шлёт поддельный (разрешённый SNI) ClientHello `tls_google.bin`;
`multidisorder` шлёт реальный ClientHello кусками вне порядка. Fake-пакет должен **дойти до DPI, но затухнуть до
сервера** — именно поэтому `--dpi-desync-ttl`. Топология ~6 хопов; рабочий диапазон TTL fake ≈ 4–6; выбран `ttl=5`.
**Важно (обнаружено позже):** после нескольких часов стабильной работы DPI «научился» отслеживать TCP-сессии,
и один только `fake,multidisorder` перестал пробивать (0/4 на всех доменах). Решение —
`--dpi-desync-fooling=badseq,md5sig`: подмена sequence-номера (badseq) + подпись MD5 SYN (md5sig) ломают
state-таблицу DPI, и соединение снова проходит стабильно (4/4). `ts` добавлять не обязательно.
Итоговая связка: `fake,multidisorder` + `split-pos=1,midsld`/`host+3` + `fake-tls` + `ttl=5` +
`fooling=badseq,md5sig`. На другой сети, если fooling не помог, сканировать TTL 3–8.
Порядок в логе `sending fake[1] → sending original ttl… → packet: id=… drop` — **норма**: оригинал переотправляется
raw-сокетом, копия из очереди дропается; `discovered hostname` / `sending …` в `--debug=1`
подтверждают, что SNI виден и режется.

**Домены.** ТВ: `www.youtube.com`, `youtube.com`, `youtu.be`, `googlevideo.com`, `i.ytimg.com`, `yt3.ggpht.com`,
`yt4.ggpht.com`, `googleusercontent.com`, `gvt1.com`. Мобильное приложение: `youtubei.googleapis.com`,
`youtube.googleapis.com`, `googleapis.com`. `gstatic.com`, `youtube-nocookie.com` — безвредно; `youtube-nocookie.com`
чаще для embed-плееров, нативное приложение ТВ его не требует; в этой сети гарантированно не подтверждался,
но в списке не мешает.

---

## 13. Фактическая рабочая конфигурация на этом роутере (Xiaomi AX3000E)

```
Роутер        192.168.31.1
Прошивка      OpenWrt 18.06 XiaoQiang, busybox 1.25.1, ARMv7
SSH           root, порт 22
Zapret        /data/zapret/nfqws   (Zapret v72.13, сборка linux-arm)
Хостлисты     /data/zapret/hostlist.txt   /data/zapret/hostlist_api.txt
Fake          /data/zapret/fake/tls_google.bin   (fake TLS ClientHello, SNI www.google.com)
Скрипт        /data/zapret/start.sh   (идемпотентный, race-safe; бэкапы start.sh.bak*)
Крон          @reboot /data/zapret/start.sh
              */5 * * * * /data/zapret/start.sh
Firewall      mangle PREROUTING + mangle OUTPUT, tcp dport 443 → NFQUEUE num 200 bypass
              UDP 443 НЕ в очереди. Плюс firewall-include `zapret_nfqws`; cron восстанавливает правила.
Offload       echo 1 > /sys/kernel/debug/ecm/front_end_ipv4_stop
```

Перезапуск демона:
```sh
for p in $(ps w | awk '$5 ~ /nfq[w]s/ {print $1}'); do kill -9 $p; done
sleep 2
/data/zapret/start.sh
```

Команда запуска (два профиля, TCP only, qnum 200):
```sh
/data/zapret/nfqws --qnum=200 \
  --filter-tcp=443 --hostlist=/data/zapret/hostlist_api.txt \
  --dpi-desync=fake,multidisorder --dpi-desync-split-pos=host+3 \
  --dpi-desync-fake-tls=@/data/zapret/fake/tls_google.bin --dpi-desync-ttl=5 \
  --dpi-desync-fooling=badseq,md5sig \
  --new \
  --filter-tcp=443 --hostlist=/data/zapret/hostlist.txt \
  --dpi-desync=fake,multidisorder --dpi-desync-split-pos=1,midsld \
  --dpi-desync-fake-tls=@/data/zapret/fake/tls_google.bin --dpi-desync-ttl=5 \
  --dpi-desync-fooling=badseq,md5sig \
  --daemon --pidfile=/var/run/nfqws.pid
```

---

## 14. Что этот метод НЕ делает (границы)

- Пробивает **SNI-фильтрацию** по перечисленным доменам. Если провайдер режет **IP-диапазоны** Google/YouTube целиком,
  ломает QUIC, перехватывает DNS/DoH, или блокирует по IP+SNI соответствию — метод не сработает без другого
  транспорта (VPN и т.п.).
- Не убирает **рекламу внутри YouTube**; цель — восстановить доступ, а не ad-free.
- Слежка/реклама **LG/смарт-ТВ** отдельно блокируется на самом ТВ (например, `/etc/hosts` для `lgsmartad`,
  `ngfts.lge.com`, `rdvs`, `snu/su.lge.com`; остановлены `admanager`, `nlpmanager`; `homePromotion=off`, `adCookie=off`,
  `personalRecommend=off`; init.d-хук `50-block-lg-spy`) и не зависит от этого роутер-обхода.
- Только **домены YouTube** в hostlist; остальной трафик не затрагивается. IPv4; требуется root и iptables/nftables.
