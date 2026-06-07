# Настройка HTTPS на Nginx с reverse proxy для backend-приложения

Документация описывает процесс настройки HTTPS на Nginx для backend-приложения, работающего на порту 8080.

Целевая аудитория: системный администратор Linux, знакомый с командной строкой, но ранее не настраивавший Nginx с TLS.

## Состав документации

- docs/nginx-https-reverse-proxy.md — основная инструкция
- nginx/backend-ssl.conf — пример конфигурации Nginx
- screenshots/ — папка для скриншотов-заглушек

## Как проверить документацию

1. Открыть файл docs/nginx-https-reverse-proxy.md.
2. Проверить, что инструкция содержит prerequisites, установку Nginx, генерацию self-signed сертификата, настройку SSL server block, proxy_pass на backend:8080, Mermaid-диаграмму и Troubleshooting.
3. Проверить пример конфигурации в nginx/backend-ssl.conf.