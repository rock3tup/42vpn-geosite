# AGENTS.md — roscomvpn-geosite (fork rock3tup)

## Что это

Персональный форк `hydraponique/roscomvpn-geosite`. Собирает `geosite.dat` из `data/*` (24 категории: `category-ru`, `whitelist`, `apple`, `microsoft`, `torrent`, `category-ads` и др.), плюс наборы `.mrs`/`.srs` для Mihomo/sing-box. Используется в личном VPN.

Это **не публичный сервис**. Имена репозиториев и формат тегов менять только с согласованием.

## Что изменено по сравнению с upstream

1. `data/whitelist` — добавлены:
   ```
   domain:sberbank.ru
   domain:sberbank.com
   ```
   `domain:` в geosite — суффиксное правило, покрывает поддомены (`www.`, `online.` и т.д.).
2. `data/microsoft` — добавлены домены входа/офиса:
   ```
   domain:microsoftonline.com
   domain:office.com
   domain:office365.com
   domain:office.net
   domain:outlook.com
   domain:login.live.com
   domain:account.microsoft.com
   domain:msauth.net
   domain:msftauth.net
   domain:aadcdn.msauth.net
   ```
3. `data/whitelist` — блок для Wildberries/Ozon (сайты + приложения):
   ```
   domain:wbbasket.ru
   domain:wbstatic.net
   domain:wbstatic.ru
   domain:wbcontent.net
   domain:wb-bank.ru
   domain:paywb.ru
   domain:wbpay.ru
   domain:ozon.com
   ```
   ВТБ уже покрыт `domain:vtb.ru`/`vtb.com`/`vtb24.ru` — добавлять не нужно.
4. `.github/workflows/build.yml`:
   - тег создаётся **после** сборки и пуша `release/`, а не до неё;
   - удалён шаг `Trigger routing update` (требовал чужой `PAT_FOR_ROUTING`).
5. `data/apple` **не трогали**: App Store (`mzstatic.com`, `apps.apple.com`, `iosapps.itunes.apple.com`) уже есть в исходниках. Проблема была в том, что upstream ставил тег до сборки, и опубликованный `.dat` отставал. У нас тег после сборки — App Store должен быть внутри (проверять: `APPLE` = 98 записей).
6. `data/category-ads` пока не расширяли: там 2 домена (`ad.mail.ru`, `alt-ad.mail.ru`). Если расширять — только явными рекламными хостами и с тестом, чтобы не сломать приложения.
7. `data/whitelist` — VDSina (2026-12-19): сайт, личный кабинет и API напрямую, чтобы кабинет не блокировал запросы с VPN-адреса:
   ```
   domain:vdsina.ru
   domain:vdsina.com
   ```
   `domain:` — суффикс, покрывает `cp.`, `api.`, `api2.`, `push.`, `www.` и остальные поддомены. Оба контура принадлежат одной компании (сертификаты `*.vdsina.ru` и `*.vdsina.com`).

## Как работает сборка

- Триггеры: `workflow_dispatch`, push в `master`/`test`. **Schedule отсутствует** — сборка по изменениям данных или вручную.
- Клонирует `v2fly/domain-list-community`, копирует туда `data/*`, собирает `dlc.dat` → `geosite.dat`, затем `.mrs` (mihomo) и `.srs` (sing-box), tag + Release.
- Push в форк может не запускать workflow. Запускать вручную:
  ```bash
  gh workflow run build.yml -R rock3tup/42vpn-geosite --ref master
  gh run list -R rock3tup/42vpn-geosite -L 3
  ```
- Формат тега: `YYYYMMDDHHMM` (12 цифр).

## Проверка артефакта (обязательно после сборки)

```bash
TAG=<tag>
curl -fsSL -o /tmp/geosite.dat \
  "https://github.com/rock3tup/42vpn-geosite/releases/download/${TAG}/geosite.dat"
curl -fsSL \
  "https://github.com/rock3tup/42vpn-geosite/releases/download/${TAG}/geosite.dat.sha256"
shasum -a 256 /tmp/geosite.dat
```

Проверить обязательные записи:
- `APPLE`: `mzstatic.com`, `apps.apple.com`, `iosapps.itunes.apple.com`; ожидаемое число записей — 98.
- `MICROSOFT`: `microsoftonline.com`, `office.com`, `outlook.com`; ожидаемо ≥ 75.
- `WHITELIST`: `sberbank.ru`, `sberbank.com`, `vdsina.ru`, `vdsina.com`; ожидаемо ≥ 475 (после VDSina — 487).
- `CATEGORY-ADS`: 2 домена (пока).

## URL для клиентов

- Предпочтительно: `https://cdn.jsdelivr.net/gh/rock3tup/42vpn-geosite@<tag>/release/geosite.dat`
  - Работает только если тег создан после сборки (сейчас так).
  - Сверять sha256 с release asset.
- Если jsDelivr отдаёт старое: `https://github.com/rock3tup/42vpn-geosite/releases/download/<tag>/geosite.dat`.
- `@release` branch через jsDelivr не использовать (404).
- `@master/release/...` рабочий, но mutable.

## Обновление

- Workflow-код **заморожен**: не синкать `.github/` из upstream без чтения диффа.
- Данные (`data/*`) синкать из upstream **выборочно**, раз в месяц, с ревью:
  ```bash
  git remote add upstream https://github.com/hydraponique/roscomvpn-geosite.git
  git fetch upstream
  git diff HEAD upstream/master -- data/
  git checkout upstream/master -- data/<file>
  ```
  После переноса **проверить, что наши строки (sberbank, microsoft login) не затёрты**; если затёрты — вернуть.
- После изменений — собрать, проверить артефакт, обновить routing JSON (если тег изменился).

## Откат

- Не удалять старые теги/релизы.
- Вернуть предыдущий тег в `rock3tup/42vpn-routing` (`HAPP/*.JSON`, поле `Geositeurl`).
- Клиенты перечитают профиль после обновления подписки.

## Запрещено

- Добавлять `PAT`, SSH-ключи, deploy-job, `chmod 777`, `StrictHostKeyChecking=no`.
- Ставить тег до сборки (это и была причина «пустых» артефактов upstream).
- Массово блокировать рекламу без теста: `block` проверяется первым и может сломать вход/оплату.
- Запускать `buildtools/deduplicate.py` без понимания: он удаляет домены, если все их IP уже в `geoip:direct`, включая наши `sberbank.ru`, `wbbasket.ru`, `ozon.com`.
- Печатать токены/секреты.
- Трогать инфраструктуру владельца (серверы, панель, VPN) из этого репозитория.

## Полезное

- Upstream: https://github.com/hydraponique/roscomvpn-geosite
- Сестринские форки: `rock3tup/42vpn-geoip`, `rock3tup/42vpn-routing`.
