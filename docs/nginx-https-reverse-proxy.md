# Настройка HTTPS на Nginx с reverse proxy для backend-приложения

## 1. Назначение документа

Документ описывает настройку HTTPS на Nginx для backend-приложения, которое работает на локальном порту 8080.

Целевая аудитория: системный администратор Linux, знакомый с командной строкой, но ранее не настраивавший Nginx с TLS.

## 2. Prerequisites

Перед началом настройки должны быть выполнены условия:

| Требование           | Описание                                            |
| -------------------- | --------------------------------------------------- |
| Сервер Linux         | Доступ по SSH к серверу                             |
| Права администратора | Возможность выполнять команды через sudo            |
| Nginx                | Установлен или будет установлен в рамках инструкции |
| Backend-приложение   | Запущено на порту 8080                              |
| OpenSSL              | Используется для генерации self-signed сертификата  |

Проверка backend-приложения:

```bash
curl http://127.0.0.1:8080
```

Ожидаемый результат: backend возвращает ответ без ошибки подключения.

[Screenshot: проверка доступности backend на порту 8080]

## 3. Установка Nginx

Для Ubuntu/Debian:

```bash
sudo apt update
sudo apt install nginx -y
```

Проверка статуса:

```bash
sudo systemctl status nginx
```

[Screenshot: статус сервиса nginx active]

## 4. Генерация self-signed сертификата

Создаём директорию для сертификатов:

```bash
sudo mkdir -p /etc/nginx/ssl
```

Генерируем сертификат и private key:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/backend.key \
  -out /etc/nginx/ssl/backend.crt
```

В процессе генерации нужно заполнить параметры сертификата. Для тестового стенда можно использовать технические значения.

[Screenshot: успешная генерация сертификата OpenSSL]

## 5. Настройка server block с SSL

Создаём конфигурационный файл:

```bash
sudo nano /etc/nginx/sites-available/backend-ssl.conf
```

Пример конфигурации:

```nginx
server {
    listen 443 ssl;
    server_name example.local;

    ssl_certificate /etc/nginx/ssl/backend.crt;
    ssl_certificate_key /etc/nginx/ssl/backend.key;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

## 6. Таблица параметров nginx.conf

| Параметр                           | Назначение                                              |
| ---------------------------------- | ------------------------------------------------------- |
| listen 443 ssl                     | Включает приём HTTPS-запросов на порту 443              |
| server_name                        | Домен или имя хоста, для которого применяется настройка |
| ssl_certificate                    | Путь к публичному сертификату                           |
| ssl_certificate_key                | Путь к private key                                      |
| location /                         | Правило обработки входящих запросов                     |
| proxy_pass                         | Адрес backend-приложения                                |
| proxy_set_header Host              | Передаёт исходный host в backend                        |
| proxy_set_header X-Real-IP         | Передаёт реальный IP клиента                            |
| proxy_set_header X-Forwarded-For   | Передаёт цепочку IP-адресов                             |
| proxy_set_header X-Forwarded-Proto | Передаёт схему исходного запроса                        |

## 7. Активация конфигурации

Создаём символическую ссылку:

```bash
sudo ln -s /etc/nginx/sites-available/backend-ssl.conf /etc/nginx/sites-enabled/backend-ssl.conf
```

Проверяем конфигурацию:

```bash
sudo nginx -t
```

Если проверка успешна, применяем изменения:

```bash
sudo systemctl reload nginx
```

[Screenshot: успешная проверка nginx -t]

## 8. Проверка работы HTTPS

Проверка через curl:

```bash
curl -k https://example.local
```

Ключ -k используется, потому что сертификат self-signed и не доверен браузером по умолчанию.

Ожидаемый результат: запрос проходит через Nginx по HTTPS и проксируется на backend-приложение на порту 8080.

[Screenshot: успешный curl-запрос по HTTPS]

## 9. Mermaid-диаграмма

```mermaid
sequenceDiagram
    participant Client as Клиент
    participant Nginx as Nginx :443
    participant Backend as Backend :8080

    Client->>Nginx: HTTPS request
    Nginx->>Nginx: TLS termination
    Nginx->>Backend: Proxy request over HTTP
    Backend-->>Nginx: Response
    Nginx-->>Client: HTTPS response
```

## 10. Troubleshooting

| Проблема                                        | Возможная причина                         | Решение                                                                       |
| ----------------------------------------------- | ----------------------------------------- | ----------------------------------------------------------------------------- |
| nginx -t возвращает ошибку                      | Ошибка синтаксиса в конфиге               | Проверить server block, скобки, пути к сертификатам                           |
| Браузер показывает предупреждение о сертификате | Используется self-signed сертификат       | Для тестового стенда это ожидаемо, для production нужен доверенный сертификат |
| 502 Bad Gateway                                 | Backend не запущен или недоступен на 8080 | Проверить curl http://127.0.0.1:8080 и статус backend-сервиса                 |
| HTTPS не открывается                            | Порт 443 закрыт firewall                  | Проверить правила firewall и доступность порта 443                            |
| После изменения конфига ничего не поменялось    | Nginx не был перезагружен                 | Выполнить sudo nginx -t и sudo systemctl reload nginx                         |

## 11. Что важно учитывать

Для production-среды self-signed сертификат использовать нельзя. Нужно применять сертификат от доверенного центра сертификации, например корпоративного CA или публичного CA.

Также желательно ограничить поддерживаемые TLS-версии и cipher suites в соответствии с требованиями информационной безопасности организации.
