# Caddy + Headscale

## Обновление Headscale с 0.27

Переход до 0.29.8 выполняется последовательно через 0.28.0: пропуск
минорной версии и прямой откат базы не поддерживаются. Перед обновлением
остановите Headscale и сохраните базу, ключи и приватную конфигурацию;
проверьте восстановление копии и совместимость настроек до запуска.
В 0.29 удалён параметр `randomize_client_port`: для прежнего значения `false`
удалите его из приватного config.yaml. При значении `true` настройку нужно
перенести в policy согласно документации Headscale. Проверьте ACL, маршруты,
DNS, DERP и подключение клиентов после каждого этапа. При откате используйте
совместимые образ и сохранённую до миграции базу; изменения после снимка
при этом не сохранятся.

На Russia unit `systemd/private-https-client-ip.service` сохраняет адрес
VPN-клиента для проверки доступа к HTTPS. Установите его отдельно в
`/etc/systemd/system/`, выполните `systemctl daemon-reload` и перезапустите
unit. Он ожидает состояния Tailscale Running перед вставкой правила, чтобы
правило оставалось перед `ts-postrouting` после перезапуска клиента. Проверьте
порядок правил и HTTPS с другого VPN-узла; изменение unit не развёртывается
Compose автоматически.

HTTPS reverse proxy для Headscale, OpenCode, Grafana и subscription-publisher.
OpenCode и Grafana доступны только из VPN: Caddy проверяет адрес TCP-клиента,
а не `X-Forwarded-For`. Headscale и origin подписок доступны публично.
Авторизация приложений сохраняется.

## Конфигурация конкретной машины

Требуются Docker Engine, Docker Compose v2+ и Make. Версии образов закреплены
в `makefiles/versions.mk`; `make versions` показывает их. Используйте команды через Make.
Для SSH delivery нужен Python 3.9+ со стандартной библиотекой.
`make install` загружает закреплённые runtime и Ruff images; `make format`
форматирует Caddyfile и Python с безопасными исправлениями импортов/линтера.

Перед первым запуском:

```sh
cp caddy.env.example caddy.env
cp headscale/config.example.yaml headscale/config.yaml
chmod 600 caddy.env headscale/config.yaml
# Заполнить оба файла значениями своего окружения.
make check
make up
```

`caddy.env` передаётся внутрь контейнера Caddy через `env_file`. Сам Caddy
подставляет `{$VARIABLE}` при чтении Caddyfile. Compose `.env` не заменяет
этот файл. Домены указываются без схемы, порта и пути.

| Переменная | Назначение |
|---|---|
| `HEADSCALE_DOMAIN` | Основной HTTPS-домен Headscale |
| `HEADSCALE_LEGACY_DOMAIN` | Совместимый вход Headscale на HTTPS-порту 8443 |
| `OPENCODE_DOMAIN` | VPN-only HTTPS для OpenCode |
| `GRAFANA_DOMAIN` | VPN-only HTTPS для Grafana |
| `JELLYFIN_INGRESS` | `jellyfin_vpn_site` включает HTTPS-вход Jellyfin только для VPN |
| `JELLYFIN_DOMAIN`, `JELLYFIN_UPSTREAM` | HTTPS-имя Jellyfin и его HTTP-адрес в VPN |
| `SUBSCRIPTIONS_DOMAIN` | Публичный HTTPS origin подписок |
| `TRANSCRIBER_WORKERS_DOMAIN` | Public TLS/gRPC endpoint for worker-only RPCs |
| `OPENCODE_ACCESS_POLICY`, `GRAFANA_ACCESS_POLICY` | `vpn_only` (default), or explicit `public_access` to preserve an existing deployment policy |
| `VPN_IPV4_CIDR`, `VPN_IPV6_CIDR` | Разрешённые VPN-подсети, совпадающие с prefixes Headscale |

В `headscale/config.yaml` задаются `server_url`, MagicDNS `base_domain`,
DNS-серверы, VPN-префиксы и `extra_records` с фактическим VPN-IP сервера.
Имена OpenCode/Grafana должны совпадать с `caddy.env`. Headscale получает
готовый YAML: shell-подстановки в нём не выполняются. Пример содержит только
демонстрационные домены, стандартные VPN-подсети и публичные DNS-серверы.
Loopback, wildcard-адреса, служебные DNS aliases и стандартные порты в общих
файлах — часть топологии, а не адреса конкретной машины.

Git игнорирует `caddy.env`, `.env*` и `headscale/config.yaml`. Сертификаты,
ключи и база Headscale живут в Docker volumes; не выгружайте их в репозиторий.
Прежние эксплуатационные заметки остаются в игнорируемом `README.local.md`.
Удаление адресов из текущих файлов не удаляет их из истории Git.

## Управление

- `make check` / `make config-check`: Compose, Caddy validate и Headscale
  configtest с примерами, без загрузки боевой конфигурации. Контейнеры проверки
  изолированы от сети и production volumes. Для загрузки образов нужен интернет.
- `make format`: штатное форматирование Caddyfile.
- `make up`: проверка наличия локальных конфигов, Compose validation и запуск.
  При изменении `caddy.env` нужна эта команда: `reload` не обновляет environment.
- `make reload`: перечитать только Caddyfile работающего контейнера.
- `make logs`: логи; `make down`: остановить стек и удалить его Compose-сети.
  Данные volumes сохраняются. Подключённые приложения могут помешать удалению сетей.
  Для остановки одного прокси используйте `docker compose --project-directory . -f compose/docker-compose.yml stop caddy`.

### Карта профилей команды

Статический сайт в `sites/personality` сравнивает профили по пяти шкалам,
включая A/T. При наличии двух процентов сравнивается положение на шкале,
иначе сравниваются буквы типа. Граф, фильтры и матрица работают в браузере. Для
`make personality-check` и полного `make check` требуется Node.js 20+.

Для обновления снимка передайте в `buildSnapshot` из `sites/personality/model.mjs`
строки `[имя, тип, [E/I, N/S, T/F, J/P, A/T]]`. Каждая шкала содержит
процент ведущей буквы от 50 до 100 или `null`. Сериализуйте результат в
игнорируемый `.runtime/caddy/personality/profiles.json` на машине публикации.
У участника без результата тип и все значения шкал равны `null`. Он виден
на графе и в матрице, а оценки сходства для его пар отсутствуют.
Публичный снимок содержит имена, типы, исходные проценты ведущих букв и оценки
пар с отметками об измеренных шкалах. Для пяти общих шкал добавляется коэффициент
Пирсона по значениям на полюсах E, N, T, J и A. JSON-массив пар `[имя, тип]`
также поддерживается.
Создайте файл
`.runtime/caddy/personality.d/viewer.caddy` с директивой
`import personality_site personality.example.com`. После включения сайта
страница и снимок профилей доступны всем по HTTPS. Поддерживаются только
`GET` и `HEAD`. Запуск и перезагрузка Caddy доставляют статические файлы из
checkout, сохраняя снимок данных.

Серверный синхронизатор раз в минуту читает строки Google Таблицы, начиная с
`A6:G`, и пересчитывает снимок тем же модулем, что использует сайт. В столбце B
нужен тип или пустая ячейка для участника без результата, в C:G — числовые
проценты ведущей буквы. При ошибке чтения или проверки продолжает работать
последний успешно рассчитанный снимок.

Для включения синхронизации активируйте Sheets API в проекте Google Cloud и
дайте выделенному сервисному аккаунту доступ «Читатель» к нужной таблице.
На машине публикации создайте `.runtime/personality-sync` с правами `700`
и поместите туда JSON-ключ `service-account.json` и `config.json` с правами
`600`. В `config.json` задайте `spreadsheetId` и `sheetName`. Выполните
`make personality-sync` от пользователя, владеющего каталогом снимка и
имеющего доступ к Docker. Для запуска раз в минуту установите
`systemd/personality-sync@.service` и `systemd/personality-sync@.timer` в
`/etc/systemd/system`, затем включите `personality-sync@<user>.timer` командой
`systemctl enable --now`. Юнит использует серверный checkout в
`/home/<user>/projects/infra/network/caddy`. Журнал доступен через
`journalctl -u personality-sync@<user>.service`.

Обновление профилей заменяет только `profiles.json`. Для отключения сайта
переместите `viewer.caddy` за пределы `personality.d`, затем выполните
`make reload`. DNS и маршрутизация остального стека при этом сохраняются.

Порты хоста: 80 (ACME), 443 (HTTPS), 8443 (совместимый вход Headscale).
Перед запуском убедитесь, что они свободны. Публичный DNS должен указывать на
сервер для выдачи сертификатов; VPN DNS для закрытых сервисов — на его VPN-IP.
Headscale API доступен внутри сети по `headscale:8080`, admin API Caddy — только
на loopback внутри контейнера.

### Сети

| Сеть | Назначение / upstream |
|---|---|
| `caddy-net` | Headscale и исходящий доступ Caddy/ACME |
| `caddy-opencode-net` | `opencode-web-ingress:4096` (standalone OpenCode Web) |
| `caddy-grafana-net` | `grafana-ingress:3000` |
| `caddy-publisher-net` | `publisher-ingress:8080` |
| `caddy-transcriber-net` | `transcriber-worker-api:50056`, worker-only gRPC via h2c |
| `caddy-metrics-net` | Prometheus → `caddy-metrics:9180/metrics` |

Все сети, кроме `caddy-net`, внутренние; ими владеет Compose этого проекта.
Приложения подключают их как external. При первом развёртывании запускайте
этот стек раньше потребителей. Метрики привязаны только к metrics-интерфейсу,
порт 9180 не опубликован на хосте.

### Самостоятельный OpenCode Web

Upstream по умолчанию для `OPENCODE_DOMAIN` — `opencode-web-ingress:4096`
из отдельного проекта `infra/opencode-web` (`compose/ingress.yaml`).
Прежний `opencode-ingress` остаётся у opencode-server из стека бота;
бот/backend продолжают пользоваться им независимо от веб-домена.
Запустите и проверьте новый сервис до переключения origin Caddy.
Если приватный `caddy.env` содержит прежний локальный `OPENCODE_UPSTREAM`,
замените его новым alias и примените environment через `make up`.
На Russia сохраните remote HTTPS origin и `tls_upgrade_origin`: менять
его на Docker alias другого хоста нельзя. Домен и access policy сохраняются.
Для отката origin верните `OPENCODE_UPSTREAM=opencode-ingress:4096`.

### Логи и метрики

Caddy пишет JSON в stdout. Access logs содержат `service=caddy`, фиксированный
`site`, status и duration; request, resp_headers и user_id удалены для защиты
URL подписок и заголовков. Error logger также удаляет request и resp_headers.
Не включайте debug/request logging без отдельной проверки маскирования.
Существующий Alloy может собирать stdout через Docker, Prometheus — `/metrics`.

Примеры запросов: Loki `{container="caddy"} | json | site="opencode"`,
Prometheus `up{job="caddy"}` и `rate(caddy_http_requests_total{job="caddy"}[5m])`.
`scripts/verify-observability.py` — отдельная runtime-проверка на VM: ей нужна
переменная окружения `SUBSCRIPTIONS_DOMAIN`, работающие Loki/Prometheus на
loopback и разрешение отправить синтетический запрос в publisher. В `check`
она не входит; не используйте реальные токены для проверки логирования.

### Headscale и exit node

Headscale на Hostkey Russia также обслуживает собственное реле DERP: регион
`900`, код `hostkey-russia`. Прямые соединения остаются предпочтительными;
при невозможности прямого канала клиенты используют этот российский сервер.
Финальная конфигурация `derp.urls: []` исключает стандартные реле Tailscale.
Эта карта общая для всех клиентов Headscale. Она управляет ретрансляцией VPN,
а не географией маршрутов провайдеров или внешними DNS/обновлениями.

DERP использует существующий HTTPS-вход Headscale на TCP 443; Compose отдельно
публикует UDP 3478 для STUN. Проверка клиентов включена: реле принимает только
узлы этой сети. Новый приватный ключ хранится в прежнем `headscale_data`.
В приватном `headscale/config.yaml` задайте действительный публичный IPv4
вместо адреса из примера; сохраняйте остальные настройки и существующие ключи.

При переходе сначала сохраните приватную конфигурацию и согласованную SQLite
backup вместе с ключами. Включите собственный DERP с временным сохранением
прежнего списка реле, проверьте `make headscale-config-check`, затем примените
через `make headscale-recreate`. Из клиентов проверьте
`tailscale debug derp 900` и реальный обмен MacBook/WSL. После успешной проверки
задайте `derp.urls: []`, пересоздайте только Headscale и убедитесь, что
`tailscale debug derp-map` содержит только регион 900. Финальный образец уже
использует эту конфигурацию. Публичность admin API/метрик не меняется.

При недоступности Russia прямые соединения могут продолжить работу, а каналы,
которым требуется реле, будут ждать восстановления. На Mac метрики сохраняются
в локальной очереди vmagent в пределах её настроенного размера. Откат карты:
восстановить защищённую копию конфигурации, проверить её и выполнить
`make headscale-recreate`; базу и ключи не удалять.

В Tailscale выберите alternate server с URL из `server_url`. Регистрация:

```sh
docker exec headscale headscale nodes register --user '<user>' --key '<registration-key>'
docker exec headscale headscale nodes list
```

Ключи регистрации не сохраняйте в Git. `headscale/99-headscale-exit-node.conf`
содержит пример host sysctl для forwarding; Compose его не применяет.
Настройка exit node, Tailscale Serve, host-маршрутизация и другие VPN-сервисы
управляются отдельно. Проверка конфигурации не доказывает работу VPN-клиента.

## Доставка и переход с прежней конфигурации

CI запускает `make check` на PR, push main и workflow_dispatch. При
`DEPLOY_ENABLED=true` успешная проверка запускает `make remote-deploy` на Russia.
Отдельный ключ ограничен root-installed `scripts/deploy-receiver.py`; SSH host
key закреплён в `VM_KNOWN_HOSTS`. Receiver принимает только probe/deploy и полный
SHA, проверяет clean main, актуальную main и fast-forward, выполняет `make up`
и проверяет Headscale health. Receipt — `~/.local/state/caddy-deploy/current.json`.
Secrets: VM_HOST, VM_USER, VM_SSH_KEY, VM_KNOWN_HOSTS. Установка receiver явная,
не выполняется кодом из следующего push. VM_PROJECT_PATH больше не используется.

Перед первым деплоем этой версии необходимо на VM:

1. Сохранить защищённую резервную копию серверных изменений, конфигурации и
   данных. Локальные и серверные Git-изменения были сверены при подготовке,
   но серверная рабочая копия сама по себе не очищается коммитом на другой машине.
2. Создать приватный `caddy.env` по примеру с действующими адресами и подсетями.
3. Сохранить существующий `headscale/config.yaml`: он больше не публикуется.
   Если он staged как новый файл, снять только его с индекса через
   `git restore --staged -- headscale/config.yaml` (файл на диске сохраняется).
4. Согласовать остальные серверные изменения до `git pull`; не применять
   `reset --hard` или `git clean` к несохранённой рабочей копии.
5. После доставки проверить Headscale health, доступ OpenCode/Grafana через VPN,
   внешний отказ 403 (в том числе с поддельным XFF) и сертификаты.

Выбранное итоговое поведение — VPN-only для OpenCode/Grafana. На момент сверки
серверный Caddyfile разрешал к ним публичный доступ. Локальный коммит сам по себе
это поведение работающего сервера не меняет.

При откате восстановите согласованную пару исходников и приватных конфигов,
проверьте конфигурацию и выполните `make up`. Не удаляйте volumes с данными и
сертификатами. Резервные копии должны храниться вне Git с ограниченным доступом.

## Transcription workers

The worker hostname accepts only POST `/whisper.WorkerService/*` over TLS/HTTP2.
Caddy proxies h2c to the dedicated internal `caddy-transcriber-net` interface;
no backend worker port is published. Each worker authenticates inside the
application with its own bearer token, scoped to its worker ID and leases.
Submission/status RPCs are not exposed by this site. Access/error logs omit
request/response objects including Authorization headers.

Set `TRANSCRIBER_WORKERS_DOMAIN` in the private `caddy.env`. Run this stack first
to create its external network before enabling transcriber's TLS overlay.
Changes to container environment require `make up`, not only `make reload`.
Existing deployments with public OpenCode/Grafana may explicitly preserve that
policy using the two `*_ACCESS_POLICY=public_access` settings; examples continue
to require VPN. Never infer a change of access policy from deployment alone.

### Stash and CLIP workers

The existing worker hostname also routes only POST worker RPCs for
`/stash.processing.v1.WorkerService/*` to `stash:50058` and
`/embed.WorkerService/*` to `clip-embedder:50057` on caddy-transcriber-net.
Each backend authenticates independently using a separate per-worker token
registry. Consumer APIs remain private. No hostname, DNS, access policy or
certificate change is required. The request body limit is 20 MB for these RPCs.

Caddyfile remains the versioned source. make up/reload atomically prepares its
runtime copy under ignored .runtime/caddy and mounts that directory read-only.
This avoids stale single-file bind mounts after Git replaces a file. make up
reloads the proxy after Compose activation; future updates need no restart.
The first transition changes the mount and recreates only Caddy.

### Grafana на другом хосте

`GRAFANA_UPSTREAM` в приватном `caddy.env` переопределяет upstream Grafana.
После переноса центра на WSL используется его tailnet endpoint; политика доступа,
домен и сертификат сохраняются. Переменная применяется через `make up`.
Локальный Docker alias остаётся значением по умолчанию для совместимости.

## Структура Compose

Файлы Docker Compose находятся в `compose/`; основной файл — `compose/docker-compose.yml`.
Команды запускайте из корня проекта через Makefile: он задаёт `--project-directory`
на корень checkout. Build contexts, bind mounts, `env_file` и секреты остаются
относительными к этому корню; имена Compose project, сервисов, сетей и томов сохранены.
При явном вызове Docker используйте `docker compose --project-directory . -f compose/docker-compose.yml ...`.
Если в приватной `.env` или окружении задан `COMPOSE_FILE`, добавьте `compose/`
к прежним именам файлов, сохранив прежний набор overlays и порядок. Для плавного
перехода Make также распознаёт прежние короткие имена, если файлы уже перенесены.
Не меняйте project name и не удаляйте прежние тома для переноса файлов.

## Location: мобильная отправка по HTTPS

Опциональный сайт принимает только отправку координат с токеном устройства.
Настройка DNS, private environment, граница API и переключение Android-клиента
описаны в [LOCATION.md](LOCATION.md). По умолчанию без `LOCATION_INGRESS` сайт
выключен; примеры и `make check` проверяют включённый и выключенный варианты.

## Grafana connection recovery

`GRAFANA_UPSTREAM` accepts a space-separated ordered list of routes to the same
Grafana instance. Set an ordered list in private `caddy.env`, for example
`GRAFANA_UPSTREAM=primary.example.invalid:3000 backup.example.invalid:3000`.
The default remains the single `grafana-ingress:3000` address. Deployment preserves
this private policy. Both paths must reach the same instance and database;
route fallback does not provide availability if that instance is down. Existing
access policy and Grafana authentication remain in force.

Caddy selects the first available route, marks transport failures unavailable
for 10 seconds and tries another route within a four-second retry budget.
Each connection attempt has a two-second dial timeout; the retry budget is not
a total deadline for an established request or streaming response. GET/HEAD may
retry after transport failure. Any method may retry a failed dial, before an
upstream connection was established. Accepted POSTs are not replayed after a
failed round trip, and HTTP 401/403/500 responses are passed through unchanged.
A successful backup response uses its real HTTP status; exhausting both paths
remains an error. See [Caddy retry semantics](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#load-balancing).

`make check` includes `grafana-check`, which compiles the actual Grafana route
and exercises primary selection, failed-dial fallback, authentication and
application-error preservation using synthetic loopback backends in network-none
containers. It sends no production traffic and does not alter the live listener.

## Настройки наблюдаемости

`monitoring/observability.json` описывает только компоненты и ресурсы этого
проекта: правила разбора логов, targets метрик и дашборды. Стандартные JSON/logfmt
логи и метрики контейнеров собираются общими средствами; пустой список ресурсов
не отключает общий сбор.

`make observability-check` проверяет пакет без сети, Docker и соседних checkout
(Python 3.9+). `make observability-export` создаёт `.observability/package.tar`;
CI публикует его как artifact. Экспорт содержит явно перечисленные файлы,
ревизию и SHA-256. Незакоммиченные ресурсы помечаются `source_state=worktree`.
Приватные `.env`, credentials и карта инфраструктуры в экспорт не входят.

В ресурсах задаётся логическое размещение `local` (сбор метрик рядом с сервисом)
или `central` (центральные провайдеры). Физическое размещение и набор других
пакетов задаются закрытой конфигурацией доставки. Сборщик строит итоговый файл
из закреплённых экспортов; обычная сборка этого проекта не зависит от них.
Копия Python-инструмента закреплена SHA-256 в `monitoring/tool.lock.json`.

Дашборд **Caddy** (`dashboards/caddy.json`) входит в центральную часть пакета.
Существующий UID сохраняет ссылку и закладки. Трафик, HTTP-коды и задержки
рассчитываются по счётчикам и гистограммам Caddy в Prometheus. Общее число
HTTP-ответов включает служебный listener метрик и HTTP-редиректы.
В Loki можно разобрать сохранённые ошибки по сайтам. Поле «Сайт» принимает
регулярное выражение по значению `site`, по умолчанию `.*`. Оно применяется к
панелям Loki. Покрытие этих панелей зависит от фильтра уровней логов в Alloy.
Prometheus также показывает сбор метрик, результат загрузки конфигурации,
состояние upstream по данным Caddy, время работы процесса, CPU и память.
Пакет доставляется через центральный Alloy.

Для мобильного Notes создайте в приватном каталоге `.runtime/caddy/notes.d/`
файл `mobile.caddy` с одной директивой
`import notes_mobile_vpn notes.example.com 100.64.0.5:18090`.
Задайте для имени split DNS и A-запись Headscale на VPN-адрес Russia.
Вход принимает только запросы из VPN к `/mobile/v1/*`. Мобильный API проверяет сессии.

## Notes через VPN

На Russia приватный файл `.runtime/caddy/notes.d/mobile.caddy` подключает
общий HTTPS-вход Notes.

```caddyfile
import notes_app_vpn notes.mralexandrov.duckdns.org 100.64.0.5:18090 notes-bot-web:8090
```

`/mobile/v1/*` идёт на VPN-порт мобильного API. Сайт и вход Telegram Mini App
идут на `notes-bot-web` через `caddy-net`. Для обоих upstream действует
`vpn_only`. `make reload` перечитывает приватный файл, сохраняя его при
обновлении версионируемого Caddyfile. Для отката используйте прежний импорт
`notes_mobile_vpn` с тем же адресом мобильного API.


## Приватная фотогалерея

На Russia задайте в закрытом `caddy.env` режим `PHOTO_GALLERY_INGRESS=photo_gallery_vpn_site`,
домен `PHOTO_GALLERY_DOMAIN` и адрес WSL через tailnet в `PHOTO_GALLERY_UPSTREAM`.
Для домена задайте запись A на tailnet-адрес Caddy и пустой DNS split route в конфигурации Headscale.
Caddy проверяет фактический адрес подключения до проксирования, сохраняет Host
и исключает запросы и заголовки из журнала доступа.
