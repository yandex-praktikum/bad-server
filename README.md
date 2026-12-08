# WebLarek. Плохой сервер

Стартер спринта 18. Для запуска нужен Docker с Compose.

## Запуск

Перед первым запуском создайте файлы окружения из примеров.

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Запустите MongoDB и импортируйте учебные данные.

```bash
docker compose up -d --wait mongo
docker compose exec -T mongo mongoimport --authenticationDatabase admin -u root -p example -d weblarek -c users --jsonArray < .dump/weblarek.users.json
docker compose exec -T mongo mongoimport --authenticationDatabase admin -u root -p example -d weblarek -c products --jsonArray < .dump/weblarek.products.json
docker compose up -d --build
```

Откройте каталог на http://localhost/. Вход доступен на http://localhost/login/, админка — на http://localhost/admin/. Учебные учётные записи описаны в [инструкции к данным](.dump/README.md).

Если порт 80 занят, задайте другой, например `BAD_SERVER_HTTP_PORT=18018 docker compose up -d`, и откройте http://localhost:18018/.
