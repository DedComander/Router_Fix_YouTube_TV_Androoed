# Промт для настройки обхода YouTube на другом роутере

Скопируйте весь текст ниже (начиная со слов «Ты — сетевой инженер») в AI-агента с доступом к SSH/терминалу роутера
(OpenCode, Claude Code, Cursor и т.п.). Заполните то, что знаете, — остальное агент спросит и проверит сам.

Полная инструкция, на которую ссылается промт:
https://github.com/DedComander/Router_Fix_YouTube_TV_Androoed/blob/main/zapret-youtube-guide.md

---

Ты — сетевой инженер. Нужно восстановить доступ к YouTube на конкретном роутере обходом SNI-фильтрации через
zapret/nfqws, **не используя VPN**, затрагивая **только домены YouTube**, и сделать конфигурацию полностью
обратимой. Работай по шагам, каждое изменение проверяй, длительные проверки запускай в фоне с логом.

## 0. Сначала собери параметры

Одним сообщением спроси то, чего не знаешь (не угадывай):

1. IP роутера, порт SSH, логин/пароль, есть ли root.
2. LAN-подсеть и IP устройств для проверки (телевизор, телефон).
3. Есть ли уже установленный zapret/nfqws и куда он распакован.
4. Разрешено ли менять iptables и добавлять cron-задачи.

Дальше определи сам по SSH:

```sh
uname -m; cat /etc/openwrt_release 2>/dev/null; busybox | head -1
ls -la /data /opt 2>/dev/null | head
cat /sys/kernel/debug/ecm/front_end_ipv4_stop 2>/dev/null
```

## 1. Жёсткие требования

- Обход **только для доменов YouTube** через hostlist. Остальной трафик не трогать.
- Заворачивать в NFQUEUE только `tcp dport 443`. **UDP/443 (QUIC) не трогать** — иначе ломается видео.
- Ничего не удалять из системных приложений/сервисов. Все изменения обратимы, перед правкой — бэкапы.
- Не использовать `blockcheck.sh`.
- Проверять доступность по факту прохождения TLS/HTTP, а не по ping.

### Требования к железу (проверь до начала)

- Нужен **root** и рабочие `iptables`/`nftables`: OpenWrt/LEDE, Keenetic + Entware, Asus + Entware/Merlin, GL.iNet,
  другие роутеры с открытой прошивкой.
- **Стоковые прошивки TP-Link / Asus / MikroTik RouterOS не подходят:** нет root/SSH и своей сборки `nfqws`.
  (Для TP-Link Archer AX53 v1 есть только экспериментальный, неофициальный порт OpenWrt — см. отдельный разбор.)
- Бинарник `nfqws` зависит от CPU: `linux-arm` (ARMv7), `linux-arm64` (aarch64), `linux-mips`/`linux-mipsel`.
- Аппаратное ускорение (ECM/NSS/flow offloading) может обходить netfilter — его нужно выключать, иначе `nfqws`
  не видит ClientHello.
- Если роутер не поддерживается — оставь его как Wi-Fi/AP, а обход подними на отдельном устройстве
  (OpenWrt-роутер, мини-ПК, Raspberry Pi) и направь на него трафик ТВ/телефонов.

## 2. Что известно из практики (не переоткрывать заново)

- Два профиля nfqws через `--new`: сначала `*.googleapis.com` со `split-pos=host+3` (иначе `midsld` перехватит
  `youtubei.googleapis.com`), затем основной `split-pos=1,midsld`.
- Рабочая связка: `--dpi-desync=fake,multidisorder` + `--dpi-desync-fake-tls=@tls_google.bin` + `--dpi-desync-ttl=5`
  + `--dpi-desync-fooling=md5sig`.
- **`badseq` не добавлять.** Он пробивает дальние серверы Google, но ломает короткий путь к кэшу провайдера:
  иконки и API работают, а видео не грузится. Если `md5sig` не хватает — пробовать `badsum` или `hopbyhop`.
- `ttl` подбирается: обычно 4–6 (фейк должен дойти до DPI, но затухнуть до сервера). Начинать с 5.
- На Qualcomm-роутерах (Xiaomi и подобные) ECM fast path обходит NFQUEUE: писать `1` в
  `/sys/kernel/debug/ecm/front_end_ipv4_stop`. Он периодически включается обратно — нужен страж (цикл каждые 5 с).
- На MediaTek/Broadcom достаточно отключить flow offloading.
- busybox: нет `bash`, `flock`, `nohup`, `setsid`, `killall`, `pidof`; `sleep` только целочисленный. Скрипты — под `sh`.

## 3. Порядок работ

### 3.1 Разведка

```sh
iptables -t mangle -S | grep -i nfqueue
ps w | grep '[n]fqws'
cat /etc/crontabs/root
```

Зафиксируй текущее состояние (для отката) в заметки.

### 3.2 Zapret

Скачай сборку `nfqws` под архитектуру роутера (например, linux-arm для ARMv7) с релизов zapret, положи в
`/data/zapret/nfqws`, `chmod +x`. Проверь запуск `--help`.

### 3.3 Hostlist'ы (только YouTube)

`/data/zapret/hostlist.txt` (основной):

```
youtube.com
www.youtube.com
m.youtube.com
youtu.be
googlevideo.com
i.ytimg.com
yt3.ggpht.com
yt4.ggpht.com
googleusercontent.com
gvt1.com
```

`/data/zapret/hostlist_api.txt` (API, отдельный профиль):

```
youtubei.googleapis.com
youtube.googleapis.com
googleapis.com
```

`googleapis.com` **не** должен быть в основном hostlist.

### 3.4 Fake TLS

Положи реальный ClientHello с разрешённым SNI (например, `www.google.com`) в
`/data/zapret/fake/tls_google.bin`. Подойдёт любой валидный TLS ClientHello-бинарник.

### 3.5 Firewall

```sh
iptables -t mangle -I PREROUTING -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass
iptables -t mangle -I OUTPUT     -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass
```

Проверь, что правил для UDP/443 нет. Для nftables — `queue num 200 bypass` в hook prerouting/output, tcp dport 443.

### 3.6 start.sh

`/data/zapret/start.sh` (идемпотентный, с lock через `mkdir`):

```sh
#!/bin/sh
BIN=/data/zapret/nfqws
LIST=/data/zapret/hostlist.txt
LIST_API=/data/zapret/hostlist_api.txt
PID=/var/run/nfqws.pid
FAKE=/data/zapret/fake/tls_google.bin
ECM=/sys/kernel/debug/ecm/front_end_ipv4_stop
LOCK=/var/run/zapret_start.lock
CUR=/data/zapret/strategy.current

DEFAULT_ARGS="--filter-tcp=443 --hostlist=$LIST_API \
--dpi-desync=fake,multidisorder --dpi-desync-split-pos=host+3 \
--dpi-desync-fake-tls=@$FAKE --dpi-desync-ttl=5 --dpi-desync-fooling=md5sig \
--new \
--filter-tcp=443 --hostlist=$LIST \
--dpi-desync=fake,multidisorder --dpi-desync-split-pos=1,midsld \
--dpi-desync-fake-tls=@$FAKE --dpi-desync-ttl=5 --dpi-desync-fooling=md5sig"

if ! mkdir "$LOCK" 2>/dev/null; then
  opid=$(cat "$LOCK/pid" 2>/dev/null)
  if [ -n "$opid" ] && kill -0 "$opid" 2>/dev/null; then exit 0; fi
  rm -rf "$LOCK"; mkdir "$LOCK" 2>/dev/null || exit 0
fi
echo $$ > "$LOCK/pid"
trap 'rm -rf "$LOCK" 2>/dev/null' EXIT INT TERM

[ -w "$ECM" ] && echo 1 > "$ECM"

if ! pgrep -f "ecm_keep.sh loop" >/dev/null 2>&1; then
  /data/zapret/ecm_keep.sh loop </dev/null >/dev/null 2>&1 &
fi

if ! pgrep -f "$BIN --qnum=200" >/dev/null 2>&1; then
  ARGS=""
  [ -s "$CUR" ] && ARGS=$(cat "$CUR" 2>/dev/null)
  [ -z "$ARGS" ] && ARGS="$DEFAULT_ARGS"
  "$BIN" --qnum=200 $ARGS --daemon --pidfile="$PID" >/dev/null 2>&1
fi

iptables -t mangle -C PREROUTING -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass 2>/dev/null || \
  iptables -t mangle -I PREROUTING -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass
iptables -t mangle -C OUTPUT -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass 2>/dev/null || \
  iptables -t mangle -I OUTPUT -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass
iptables -t mangle -D PREROUTING -p udp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass 2>/dev/null
iptables -t mangle -D OUTPUT     -p udp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass 2>/dev/null
exit 0
```

`chmod +x`, проверить `sh -n`.

### 3.7 Проверка

С клиента в LAN:

```sh
curl -sk -o /dev/null -w '%{http_code}\n' --max-time 8 https://www.youtube.com/
curl -sk -o /dev/null -w '%{http_code}\n' --max-time 8 https://youtubei.googleapis.com/
```

Ожидается `200`/`206`/`404`. Если таймаут — переходи к 3.8.

### 3.8 Подбор стратегии (если не работает)

Проверяй по реальному транзиту, а не только по TLS: возьми прямой URL видео и качай 1 МБ:

```sh
curl -sS -o /dev/null -w '%{http_code} %{size_download} %{speed_download}\n' -r 0-1048575 "<videoplayback-url>"
```

Перебирай `fooling` (`md5sig`, `badsum`, `hopbyhop`) и `ttl` 3–8, затем `fake,multisplit` и `split-pos`.
**Не начинай с `badseq`.**

### 3.9 Cron и автоматика

Минимум:

```sh
echo '@reboot /data/zapret/start.sh' >> /etc/crontabs/root
echo '*/5 * * * * /data/zapret/start.sh' >> /etc/crontabs/root
/etc/init.d/cron restart
```

Автоматика (рекомендуется): `ecm_keep.sh` (держит ECM выключенным; цикл 5 с + cron `*/1`) и `watchdog.sh`
(cron `*/2`: проверяет канарейки и при деградации перебирает стратегии из `strategies.txt`).
Готовые скрипты и полное описание — в инструкции, раздел 15:
https://github.com/DedComander/Router_Fix_YouTube_TV_Androoed/blob/main/zapret-youtube-guide.md

### 3.10 Канарейки для watchdog

- API-профиль: `youtubei.googleapis.com`, 6 проб, здорово при ≥ 5.
- Основной профиль: `manifest.googlevideo.com`, 4 пробы, здорово при ≥ 3.
- **Локальный кэш провайдера** (видео): IP из conntrack в диапазоне провайдера + `curl --resolve www.youtube.com:443:<IP>`;
  контрольная проба на тот же IP с SNI `www.google.com` отличает блокировку от мёртвого узла.
- Все пробы только `curl -4`: если в сети есть только ULA IPv6 без глобального маршрута, `-6` всегда даёт таймаут.
- `www.youtube.com` и `i.ytimg.com` **с самого роутера** могут давать 0/5 при рабочем транзите — не использовать
  их как локальные пробы.

## 4. Критерии готовности

1. `ecm=1` (если ECM есть), `nfqws` запущен, в его cmdline видно оба профиля.
2. С ПК и телефона: YouTube открывается, **видео реально играет** (не только иконки).
3. На ТВ приложение YouTube запускается и воспроизводит видео.
4. Cron содержит автозапуск; после `reboot` всё поднимается само.
5. Откат проверен и описан.

## 5. Формат отчёта

В конце пришли:

- что за роутер/прошивка/архитектура;
- итоговую стратегию (mode, split-pos, ttl, fooling) и почему выбрана;
- результаты проверки (коды/скорость по 2–3 доменам и видео-сегменту);
- список созданных файлов и cron-строк;
- как откатить (команды);
- что осталось проверить вручную (например, кнопку/приложение на ТВ).
