# Второй регион Headscale

Finland (901) обслуживает DERP по IPv4 на TCP 443 и STUN на UDP 3478.
Клиент сверяет SHA-256 полного TLS-сертификата с картой, полученной от
Headscale. DNS для соединения с 901 не требуется. На Finland
[Caddy L4](https://github.com/MrAlexandrovOrganization/vless-server/tree/8a01fa7e301e08cb4daec52e1de89b0320055042/edge)
направляет TLS без SNI к derper на TCP 8443 и соединения с SNI к Xray.
Поле hostname должно оставаться IPv4-адресом. Настройку общего входа
и ограничение внешнего доступа к 8443 выполняйте по README vless-server.
Сначала проверьте доступность 443 снаружи, затем публикуйте карту. При
миграции с 8443 дождитесь обновления карты перед закрытием старого порта.

## Установка на Finland

Установка хостовой службы выполняется отдельно от CI/CD Russia. Нужны Linux
amd64 с systemd, OpenSSL, действующий tailscaled этой сети и доступ к его
локальному сокету для проверки ключей. На машине сборки нужны Make и Go с
автовыбором toolchain. Версия derper берётся из makefiles/versions.mk.
Выполните `make derper-build`, передайте `.runtime/derper/derper` и
`systemd/derper.service` по SSH на Finland и сверьте SHA-256 с локальными.
Проверьте, что IP назначен хосту, а TCP 8443 и UDP 3478 свободны.

Из каталога с этими двумя файлами выполните от root, заменив адрес примера.

```sh
install -m 755 derper /usr/local/bin/derper
install -m 644 derper.service /etc/systemd/system/derper.service
echo DERP_IP=192.0.2.11 > /etc/derper.env
systemd-analyze verify /etc/systemd/system/derper.service
systemctl daemon-reload
systemctl enable --now derper
openssl x509 -in /var/lib/derper/192.0.2.11.crt -noout -dates -fingerprint -sha256
```

Сохраните закрытую резервную копию /var/lib/derper вне Git. При первом запуске
derper создаёт ключ узла, ключ TLS и сертификат сроком на год. До окончания
срока запланируйте замену сертификата с обновлением отпечатка в карте.
Следите за сроком через `openssl x509 -checkend 2592000 -noout -in FILE.crt`.
Для обновления бинарного файла сохраните состояние и перезапустите derper.

Если tailscaled использует ограниченный CONNECT для управления, добавьте IPv4
Finland к существующему NO_PROXY через локальный systemd drop-in tailscaled.
Сохраните остальные исключения, выполните daemon-reload и restart tailscaled
через публичный SSH. Проверьте прежний регион 900 и состояние Running.

## Публикация на Russia

Подготовьте копию derp-finland.example.yaml с фактическим IP и отпечатком
сертификата из доверенного SSH-сеанса (нижний регистр без двоеточий).
Сверьте отпечаток с ответом внешнего TLS-порта. Поместите карту в том
headscale_data под именем derp-finland.yaml, доступным Headscale для чтения.
Сохраните резервную копию приватной конфигурации, ключей и SQLite через
SQLite backup API. В headscale/config.yaml задайте
`derp.paths: [/var/lib/headscale/derp-finland.yaml]` внутри блока derp
(ключ `paths`). Оставьте встроенный регион 900 и пустой список urls.

Выполните `make headscale-config-check` и `make headscale-recreate`.
Configtest использует пустой tmpfs, поэтому обязательно проверьте реальную
карту на клиентах через `tailscale debug derp-map`. Сверьте оба региона,
CertName и порты. Проверьте `tailscale netcheck`, `tailscale debug derp 901`,
прохождение данных зарегистрированного клиента и журнал derper.
Диагностика использует случайный ключ, для которого ожидается отказ
в ретрансляции. HTTP 80 и IPv6 на этом реле отключены.

Для отката верните прежний paths и повторите проверку и пересоздание
Headscale. Дождитесь карты без 901 и проверьте 900 до отключения derper.
Удалите только добавленное исключение NO_PROXY на Finland. Сохраните ключи.

## Связность Grafana с Finland и Russia

На WSL у Grafana свой клиент Tailscale. Он выбирает прямой UDP, при
невозможности — UDP peer relay на Russia, затем HTTPS DERP. Финский регион
901 может отвечать локально на Finland, оставаясь недоступным для WSL.
Для согласования нового соединения, в том числе через peer relay, нужен
доступ к домашнему DERP получателя. Поэтому на Finland предпочтителен
доступный обоим концам регион 900. Регион 901 остаётся в карте.

### Настройка peer relay на Russia

Требуются поддержка peer relay в Headscale и обоих клиентах, прямой UDP
от обоих клиентов до Russia, свободный UDP 41642 и внешний IPv4 Russia.
Команды выполняются один раз на хосте. Сетевые настройки и политика в БД
Headscale сохраняются отдельно от выпуска Caddy. Перед изменением сохраните
резервную копию, включая SQLite, и проверьте доступ к узлам.

1. Получите действующую политику командой `sudo docker exec headscale headscale policy get`.
   Сохраните её в приватном файле. Добавьте в `grants` объект из
   [grafana-relay.grant.json](grafana-relay.grant.json) после сверки адресов.
   Он разрешает использовать реле Russia только Grafana и Finland. Сохраните
   действующие разрешения на IP-трафик. В исходной политике этой установки
   оба раздела `acls` и `grants` отсутствовали, поэтому перед первым app grant
   прежний полный доступ пришлось задать явно через `src: ["*"]`,
   `dst: ["*", "autogroup:internet"]`, `ip: ["*"]`. Не добавляйте такое
   разрешение в сеть с ограничивающей политикой.
2. Проверьте копию командой
   `sudo docker exec -i headscale headscale policy check -f /dev/stdin < policy.next`.
   Сверьте исходную политику ещё раз и подготовьте автоматический откат при потере связи.
3. На Russia выполните `sudo tailscale set --relay-server-port=41642 --relay-server-static-endpoints=192.0.2.10:41642`,
   подставив реальный публичный адрес. Для БД новые порты не нужны.
   Примените политику через `sudo docker exec -i headscale headscale policy set --force -f /dev/stdin < policy.next`.
   Сверьте readback и проверьте сохранение доступа с других узлов.
4. На Finland установите файл из `systemd/tailscale-derp-preference.service`
   с режимом 0644 в `/etc/systemd/system/`, выполните `sudo systemctl daemon-reload`
   и `sudo systemctl enable --now tailscale-derp-preference.service`.
   Служба применяет предпочтение после запуска tailscaled и не блокирует
   его работу при собственной ошибке. Команда `tailscale debug force-prefer-derp`
   относится к диагностическому интерфейсу. При обновлении Tailscale проверяйте
   поддержку команды и поле `Self.Relay` в `tailscale status --json`.
   Отказ всей площадки Russia этим резервированием не покрывается.

### Проверка и откат

На WSL запускайте проверки внутри `docker exec grafana-tailnet`.
`tailscale debug peer-relay-servers` должен показать Russia, а
`tailscale ping --until-direct=false --c=5 100.64.0.6` — работающий путь.
На Russia проверьте `sudo tailscale debug peer-relay-sessions`.
После пересоздания Grafana и её VPN-контейнера повторите запросы Route и English.
При контролируемой проверке ограничивайте исходящий UDP только в пространстве
имён Grafana с таймером автоматического снятия ограничений. Заблокируйте
прямой порт 41641 обоих узлов, затем дополнительно 41642 Russia. На первом
этапе проверьте peer relay, на втором — DERP 900. На каждом этапе открывайте
новые подключения PostgreSQL к обоим адресам и проверяйте чтение с ролью
Grafana. Снимите временные правила и проверьте метрики `grafana_probe_sql_up`
и `grafana_probe_vpn_path`. Потеря связи с DERP 901 отдельно видна в
`grafana_probe_derp_up`.

Для отката сначала убедитесь, что исходный путь работает. На Finland
выполните `sudo systemctl disable --now tailscale-derp-preference.service`.
На Russia восстановите предыдущую политику через `policy check` и `policy set`
с учётом последующих изменений, затем выполните
`sudo tailscale set --relay-server-port= --relay-server-static-endpoints=`.
Повторите проверки обоих источников и доступности остальных узлов.
