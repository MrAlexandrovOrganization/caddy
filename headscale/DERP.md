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
