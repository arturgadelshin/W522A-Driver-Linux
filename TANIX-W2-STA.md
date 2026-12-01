# Tanix W2 — STA bring-up (что добавляет этот форк)

Этот форк расширяет апстрим [Aexe-Software/W522A-Driver-Linux](https://github.com/Aexe-Software/W522A-Driver-Linux)
комплектом запуска чипа W522A/W155S1 в режиме **STA** (клиент роутера) на главном ядре Linux.

Железо: **Tanix W2** (Amlogic), Ubuntu 26.10, ядро `6.18.64-meson64` (aarch64).
Изменения переданы апстриму: [PR #1](https://github.com/Aexe-Software/W522A-Driver-Linux/pull/1).

## Что добавлено (3 коммита, hardware-validated)

1. **host_sta-кит** — `driver/local_ap_scripts/host_sta/`: systemd-юниты (`w1-bringup` —
   автономный bring-up ~2.5 мин от подачи питания; `w5watch` — watchdog от клинов;
   `wpa_supplicant@w522a`), networkd-профиль (DHCP, wifi = metric 600 → fallback-нога),
   конфиги драйвера для `/etc/aml-wifi/`, шаблон wpa_supplicant, `INSTALL.md`
   и гайд `W522A-WIFI-BRINGUP.md`.
2. **CHANGELOG RUN #4-#7** — журнал экспериментов: route-hijack, мёртвая очередь AC_BE,
   mangle CS6, TX-wedge, физический failover-тест (17 мин без кабеля, 12/12 проб, ноль потерь).
3. **`cfg_txaggr=0`** в `aml_wifi_drv_cfg_sta.conf` — ключевой фикс TX-wedge:
   96 МБ upload подряд без единого клина, upload 32-40 Мбит/с, ICMP 0% потерь.

## Обходы багов прошивки W155S1 (на этой плате)

| Проблема | Обход |
|---|---|
| Очередь AC_BE мертва (DSCP0/TID0) | весь исходящий трафик → DSCP CS6 (mangle, в w1-bringup) |
| TX A-MPDU клинит весь чип (~16 МБ bulk upload) | `cfg_txaggr=0` (см. PR) |
| Клин прочего происхождения | `w5watch`: детект + bounce интерфейса |

## Документация

- Гайд по запуску: `driver/local_ap_scripts/host_sta/W522A-WIFI-BRINGUP.md`
- Установка: `driver/local_ap_scripts/host_sta/INSTALL.md`
- Полный журнал находок: `driver/CHANGELOG.md`

Лицензия: GPL-2.0 (как у апстрима).
