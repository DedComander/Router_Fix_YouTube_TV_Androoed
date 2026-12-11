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
CUR=/opt/zapret/strategy.current

# рабочий набор по умолчанию (если strategy.current нет/пуст)
DEFAULT_ARGS="--filter-tcp=443 --hostlist=$LIST_API \
--dpi-desync=fake,multidisorder --dpi-desync-split-pos=host+3 \
--dpi-desync-fake-tls=@$FAKE --dpi-desync-ttl=5 --dpi-desync-fooling=md5sig \
--new \
--filter-tcp=443 --hostlist=$LIST \
--dpi-desync=fake,multidisorder --dpi-desync-split-pos=1,midsld \
--dpi-desync-fake-tls=@$FAKE --dpi-desync-ttl=5 --dpi-desync-fooling=md5sig"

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

# 1b) держать ECM выключенным: на Xiaomi он периодически включается обратно,
#     и тогда nfqws перестаёт видеть ClientHello (см. раздел 15)
if ! pgrep -f "ecm_keep.sh loop" >/dev/null 2>&1; then
  /opt/zapret/ecm_keep.sh loop </dev/null >/dev/null 2>&1 &
fi

# 2) nfqws — TCP 443, два профиля. API-профиль ПЕРВЫМ (host+3 рвёт "youtube").
#    Набор аргументов берётся из strategy.current (его пишет watchdog, раздел 15);
#    если файла нет — используется DEFAULT_ARGS выше.
if ! pgrep -f "$BIN --qnum=200" >/dev/null 2>&1; then
  ARGS=""
  [ -s "$CUR" ] && ARGS=$(cat "$CUR" 2>/dev/null)
  [ -z "$ARGS" ] && ARGS="$DEFAULT_ARGS"
  "$BIN" --qnum=200 $ARGS --daemon --pidfile="$PID" >/dev/null 2>&1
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

Минимум (только запуск nfqws):

```sh
echo '@reboot /opt/zapret/start.sh' >> /etc/crontabs/root
echo '*/5 * * * * /opt/zapret/start.sh' >> /etc/crontabs/root
/etc/init.d/cron restart
```

Полный набор с автоматикой (watchdog + страж ECM, раздел 15) — четыре строки:

```sh
echo '@reboot /data/zapret/start.sh' >> /etc/crontabs/root
echo '*/5 * * * * /data/zapret/start.sh' >> /etc/crontabs/root
echo '* * * * * /data/zapret/ecm_keep.sh >/dev/null 2>&1' >> /etc/crontabs/root
echo '*/2 * * * * /data/zapret/watchdog.sh >/dev/null 2>&1' >> /etc/crontabs/root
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
- **Другой DPI/регион:** если `ttl=5` не работает — подбирайте `--dpi-desync-ttl` (3–8) и `--dpi-desync-fooling`
  (`md5sig`, `badsum`, `hopbyhop`). Начинать с `md5sig` **без** `badseq`: `badseq` может ломать короткий путь к
  кэшу провайдера (раздел 15.9).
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
**Но `badseq` оказался вреден (раздел 15.9):** видео-сегменты отдаёт кэш провайдера в ~6 хопах от вас, и на таком
коротком пути фейк с `badseq` долетает до кэша и ломает рукопожатие — иконки/API работают, видео нет.
Итоговая связка: `fake,multidisorder` + `split-pos=1,midsld`/`host+3` + `fake-tls` + `ttl=5` +
`fooling=md5sig`. `badseq` не добавлять; если `md5sig` не хватает — пробовать `badsum` или `hopbyhop`.
На другой сети сканировать TTL 3–8 и варианты fooling (`md5sig`, `badsum`, `hopbyhop`).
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
Стратегии     /data/zapret/strategies.txt    (9 кандидатов desync, по одному в строке; idx 0 = md5sig)
Активная      /data/zapret/strategy.current  (её пишет watchdog; читает start.sh)
Watchdog      /data/zapret/watchdog.sh       (cron */2: ECM + 3 канарейки + перебор)
Кэш-канарейка /data/zapret/ggc.good          (IP узлов кэша провайдера, отдававших YouTube-SNI)
Страж ECM     /data/zapret/ecm_keep.sh       (cron */1 + loop каждые 5 с из start.sh)
Лог           /data/zapret/watchdog.log
Крон          @reboot /data/zapret/start.sh
              */5 * * * * /data/zapret/start.sh
              * * * * *   /data/zapret/ecm_keep.sh
              */2 * * * * /data/zapret/watchdog.sh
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
  --dpi-desync-fooling=md5sig \
  --new \
  --filter-tcp=443 --hostlist=/data/zapret/hostlist.txt \
  --dpi-desync=fake,multidisorder --dpi-desync-split-pos=1,midsld \
  --dpi-desync-fake-tls=@/data/zapret/fake/tls_google.bin --dpi-desync-ttl=5 \
  --dpi-desync-fooling=md5sig \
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

---

## 15. Автоматизация: watchdog (автоперебор стратегий) + страж ECM

### 15.1 Зачем это нужно

Десинк — это гонка с DPI. Со временем фильтр ужесточается, и рабочая связка перестаёт пробивать. На этом роутере так
уже случалось: `fake,multidisorder` + `ttl=5` давал 0/4 на всех доменах, пока не добавили `fooling=md5sig`
(подробности, почему именно `md5sig`, а не `badseq` — в 15.9).
Вручную перебирать `ttl`/`fooling`/`split-pos` каждый раз, когда «опять подтормаживает», неудобно.

Кроме того, на Xiaomi AX3000E найден второй, более частый виновник: **ECM fast-path периодически включается обратно**
(`/sys/kernel/debug/ecm/front_end_ipv4_stop` становится `0`). Пока он включён, forwarded ClientHello обходит NFQUEUE,
nfqws его не видит — и YouTube перестаёт нормально грузиться у всех клиентов. Проверено на реальном транзите:
при `ecm=0` — 0–1 успех из 5 на всех доменах, сразу после `echo 1` — 5/5. На практике за двое суток страж поймал
**56 сбросов** (примерно раз в 40 минут) — то есть цикл каждые 5 секунд действительно нужен, а не «на всякий случай».

Поэтому автоматика делает две вещи:

1. **постоянно держит ECM выключенным** (цикл каждые 5 секунд + cron каждую минуту);
2. **если прохождение всё равно плохое — перебирает стратегии** и оставляет рабочую, без ручного вмешательства.

### 15.2 Файлы

| Файл | Назначение |
|---|---|
| `/data/zapret/strategies.txt` | Список кандидатов. Одна строка = полный набор аргументов `nfqws` (без `--qnum` и `--daemon`), оба профиля через `--new`. Порядок строк = приоритет. |
| `/data/zapret/strategy.current` | Активная стратегия (её читает `start.sh`). Удалить файл → вернуться к встроенному рабочему дефолту. |
| `/data/zapret/watchdog.sh` | Проверка здоровья + автоперебор. Запуск по cron `*/2`. |
| `/data/zapret/ecm_keep.sh` | Страж ECM. `ecm_keep.sh loop` — вечный цикл с шагом 5 с; без аргумента — одна проверка (cron `*/1`). |
| `/data/zapret/watchdog.log` | Журнал. Ротация: при 300 строках остаются последние 150. |
| `/data/zapret/watchdog.last` | Время последнего неудачного перебора (backoff 15 минут). |
| `/data/zapret/watchdog.state` | Номер последней удачной стратегии (для журнала). |
| `/data/zapret/ggc.good` | IP узлов кэша провайдера, которые уже отдавали YouTube-SNI (самокалибрующаяся канарейка кэша). |

### 15.3 Как работает watchdog

1. **ECM.** Если `front_end_ipv4_stop != 1` — пишет `1` и запоминает время. В течение 3 минут после этого пассивный
   сигнал игнорируется: старые «зависшие» SYN ещё висят в conntrack и иначе вызвали бы ложный перебор.
2. **Живость nfqws.** Если процесса нет — запускает `start.sh`.
3. **Активные канарейки** — `curl -4` (только IPv4: в этой сети есть ULA `fd00::/8`, но нет глобального IPv6,
   поэтому `-6` всегда даёт таймаут):
   - `youtubei.googleapis.com` — API-профиль (`host+3`), 6 проб, здорово при ≥ 5;
   - `manifest.googlevideo.com` — основной профиль (`1,midsld`), 4 пробы, здорово при ≥ 3;
   - **локальный кэш провайдера** (`188.43.0.0/16`, ~6 хопов) — сегменты видео отдаются не с серверов Google,
     а с кэша внутри сети провайдера. Проба: `curl --resolve www.youtube.com:443:<IP кэша>`. IP берутся из
     conntrack (живые соединения клиентов) и из `/data/zapret/ggc.good`; в «доверенные» попадает только узел,
     который хотя бы раз отдал YouTube-SNI, — поэтому «привередливый» узел не выглядит как блокировка.
     Контрольная проба на тот же IP с SNI `www.google.com` (его nfqws не трогает) отличает блокировку
     от мёртвого/ротируемого узла: если Google-SNI тоже не отвечает — это не блокировка, канарейка молчит (`n/a`).

   Почему не `www.youtube.com`: **с самого роутера** (цепочка OUTPUT) он даёт 0/5 даже при полностью рабочем
   транзите — это локальная особенность, а не блокировка. `manifest.googlevideo.com`, `youtube.com`, `m.youtube.com`,
   `redirector.googlevideo.com` с роутера стабильно 5/5, и при этом именно `manifest` без десинка падает (0/4),
   то есть он реально чувствителен к DPI. `youtubei` без десинка может проходить — поэтому основной профиль
   проверяется отдельной канарейкой.
4. **Пассивный сигнал.** Число «зависших» (`SYN_SENT`) соединений из LAN к диапазонам Google (включая `188.43.`).
   Если API-канарейка просела (4–5 из 6) и таких SYN ≥ 6 — считаем деградацией.
5. **Второй раунд** перед действием — защита от случайной флаки (одного плохого окна).
6. **Перебор.** Применяет кандидатов по порядку (сначала idx 0 — эталон), после каждого перезапускает nfqws и меряет
   канарейки. Первая стратегия с `api ≥ 5/6`, `main ≥ 2/3` **и рабочим кэшем** (если он известен) фиксируется
   в `strategy.current`.
7. **Если ничего не подошло** — возвращает прежнюю стратегию, пишет время в `watchdog.last` и 15 минут не перебирает,
   чтобы не рвать соединения каждые 2 минуты.

Watchdog **не трогает QUIC/UDP** и не меняет hostlist'ы — только параметры desync.

### 15.4 Установка (этот роутер)

Файлы уже разложены в `/data/zapret`. Остаётся cron:

```sh
echo '* * * * * /data/zapret/ecm_keep.sh >/dev/null 2>&1' >> /etc/crontabs/root
echo '*/2 * * * * /data/zapret/watchdog.sh >/dev/null 2>&1' >> /etc/crontabs/root
/etc/init.d/cron restart
```

`start.sh` при каждом запуске (в том числе `@reboot`) поднимает `ecm_keep.sh loop`, если его ещё нет, — поэтому ECM
контролируется каждые 5 секунд, а cron раз в минуту страхует, если цикл почему-то умер.

### 15.5 Проверка

```sh
tail -20 /data/zapret/watchdog.log
```

Здоровый вид:

```
2026-12-09 16:22:50 probe api=6/6 main=4/4 ggc=n/a stuck=0 idx=0 ecm=1
```

`ggc=` — состояние кэша провайдера: `2/1` значит «2 успешных YouTube-пробы, 1 живой узел»; `n/a` — сейчас нет
доверенного узла кэша (никто не смотрел видео и старый IP ротировался), это нормально и перебора не вызывает.

При смене стратегии в логе будет `START SWEEP ...`, строки `try idx=N -> api=.../6 main=.../3 ggc=.../...` и
`SWITCHED to idx=N`. Если сработал страж ECM — `ECM was '0' -> forced to 1`.

### 15.6 Как добавить свою стратегию

Дописать строку в `strategies.txt` (полный набор аргументов, оба профиля через `--new`). Watchdog попробует её при
следующем переборе. Порядок строк = приоритет; idx 0 — эталон.

### 15.7 Как отключить автоматику (обратимо)

```sh
sed -i '/zapret\/watchdog.sh/d;/zapret\/ecm_keep.sh/d' /etc/crontabs/root
/etc/init.d/cron restart
kill $(pgrep -f 'ecm_keep.sh loop') 2>/dev/null
rm -f /data/zapret/strategy.current   # вернуться к дефолту из start.sh
/data/zapret/start.sh
```

### 15.8 Ограничения

- Перебор занимает до нескольких минут: каждый кандидат — это рестарт nfqws и пробы. Во время перебора активные
  соединения рвутся. Это плата за автоматическое восстановление; в здоровом состоянии watchdog только читает пробы.
- Локальные пробы с роутера не полностью эквивалентны транзиту. Поэтому сигналов три (API + `manifest` +
  локальный кэш), а транзит стоит периодически проверять с клиента.
- Если провайдер начнёт резать IP-диапазоны Google целиком или сломает QUIC, перебор стратегий не поможет — это
  граница метода (раздел 14).

### 15.9 Разбор: «иконки грузятся, а видео — нет»

Симптом: телефон показывает обложки/иконки, но видео не стартует; ТВ не грузит ничего. При этом
`api=6/6 main=4/4` — то есть watchdog считал соединение здоровым.

Причина оказалась не в самом DPI-обходе, а в **конкретном сочетании fooling-опций**. Сегменты видео отдаёт
не сервер Google, а кэш внутри сети провайдера (`188.43.61.144`, ~6 хопов; в трассировке DPI — 5-й хоп
`188.43.226.102`). Связка `--dpi-desync-fooling=badseq,md5sig`:

| Куда | badseq,md5sig | md5sig |
|---|---|---|
| `youtubei.googleapis.com` (API, иконки) | 6/6 | 6/6 |
| `manifest.googlevideo.com` (дальний Google) | 4/4 | 4/4 |
| кэш провайдера, TLS с YouTube-SNI | **0/2 (таймаут)** | 2/2 |
| реальный сегмент `videoplayback` (1 МБ) | **0 байт** | 206, ~5 МБ/с, затем 6/6 |

То есть `badseq` «травил» соединение именно на коротком пути к кэшу (фейковый пакет долетал до узла/DPI и
ломал рукопожатие), а на дальнем пути затухал по TTL — поэтому иконки и API работали, а видео нет.
`badseq` в этой сети вообще лишний: `md5sig` сам по себе проходит и кэш, и дальние узлы.

Что сделано:

- рабочая стратегия (idx 0 в `strategies.txt` и `DEFAULT_ARGS` в `start.sh`) переведена на `fooling=md5sig`;
  `badseq,md5sig` оставлен ниже в списке как совместимый вариант;
- в watchdog добавлена канарейка локального кэша (см. 15.3), чтобы такой случай больше не выглядел «здоровым»;
- проверено на живых сегментах: `md5sig` — 206/2 МБ за ~0.4 с, кэш 6/6; `badseq` — 0 байт.

Практический вывод: «иконки есть, видео нет» = почти всегда проблема пути к `googlevideo`/кэшу, а не к API.
Смотреть в логе `ggc=` и пробовать `fooling=md5sig`.

