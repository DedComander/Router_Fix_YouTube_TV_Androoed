# Router_Fix_YouTube_TV_Androoed

Обход SNI-блокировки YouTube на роутере через **zapret / nfqws** — только домены YouTube, без VPN, с автоматическим
восстановлением (watchdog + страж ECM). Проверено на Xiaomi AX3000E (OpenWrt 18.06, ARMv7), ТВ LG webOS и Android/iPhone.

## Файлы

| Файл | Что это |
|---|---|
| [zapret-youtube-guide.md](zapret-youtube-guide.md) | Полная инструкция: от разведки до автоматики и диагностики (15 разделов). |
| [PROMPT-another-router.md](PROMPT-another-router.md) | Готовый промт для AI-агента: настроить то же самое на **другом** роутере. |

## Коротко

- `nfqws` в `mangle PREROUTING/OUTPUT`, только `tcp dport 443`, `NFQUEUE 200 bypass`. UDP/443 (QUIC) не трогаем.
- Два профиля: `*.googleapis.com` (`split-pos=host+3`) **первым**, затем основной (`split-pos=1,midsld`).
- Рабочая связка: `--dpi-desync=fake,multidisorder` + `--dpi-desync-fake-tls=@tls_google.bin` + `ttl=5` +
  `--dpi-desync-fooling=md5sig`.
- **Не использовать `badseq`:** он ломает короткий путь к кэшу провайдера — иконки и API работают, видео нет
  (раздел 15.9 инструкции).
- На Qualcomm-роутерах (Xiaomi) обязательно выключить ECM fast path
  (`/sys/kernel/debug/ecm/front_end_ipv4_stop = 1`) — иначе nfqws не видит ClientHello.
- Автоматика: `ecm_keep.sh` держит ECM выключенным каждые 5 с, `watchdog.sh` (cron `*/2`) проверяет канарейки
  (API, `manifest`, локальный кэш провайдера) и при деградации перебирает стратегии из `strategies.txt`.

## Проверка

С клиента в LAN:

```sh
curl -sk -o /dev/null -w '%{http_code}\n' --max-time 8 https://www.youtube.com/
curl -sk -o /dev/null -w '%{http_code}\n' --max-time 8 https://youtubei.googleapis.com/
```

Ожидается `200`/`206`/`404` (любой ответ = TLS прошёл).

## Откат

```sh
for p in $(ps w | awk '$5 ~ /nfq[w]s/ {print $1}'); do kill -9 $p; done
iptables -t mangle -D PREROUTING -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass
iptables -t mangle -D OUTPUT     -p tcp --dport 443 -j NFQUEUE --queue-num 200 --queue-bypass
sed -i '/zapret/d' /etc/crontabs/root && /etc/init.d/cron restart
```

Подробности — в инструкции, разделы 10 и 15.7.
