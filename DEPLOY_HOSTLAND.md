# Деплой на Hostland (shared hosting, SSH)

Инструкция рассчитана на обычный shared hosting с SSH и MySQL.

## 1. Что должно быть заранее

- домен: `YOUR_DOMAIN.TLD`
- включён SSH
- создана MySQL-база
- есть доступ в панель Hostland

## 2. Залить проект на хостинг

Загрузите проект в директорию сайта, например:

```bash
/home/USERNAME/your-project
```

## 3. Подготовить `.env`

Создайте `.env` на основе `.env.example`.

Минимально заполните:

```env
APP_NAME="CarSensor Dashboard"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://YOUR_DOMAIN.TLD
APP_TIMEZONE=Europe/Berlin
APP_LOCALE=ru

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=YOUR_DB_NAME
DB_USERNAME=YOUR_DB_USER
DB_PASSWORD=YOUR_DB_PASSWORD

JWT_SECRET=PUT_LONG_RANDOM_SECRET_HERE
SCRAPER_SITEMAP_URL=https://www.carsensor.net/robots.txt
```

## 4. Настроить PHP в SSH

Создайте или отредактируйте файл `~/.bash_profile`:

```bash
PATH=/usr/local/php/php-8.2/bin:~/.local/bin:$PATH
export PATH
```

После этого переподключитесь по SSH.

## 5. Установить Composer, если он не доступен

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```

## 6. Установить backend-зависимости

```bash
cd /home/USERNAME/your-project
php ~/composer.phar install --no-dev --optimize-autoloader
```

## 7. Собрать frontend

Если Node.js активирован на аккаунте:

```bash
npm install
npm run build
```

Если удобнее, собери frontend локально и потом загрузи уже готовую папку `public/build/`.

## 8. APP_KEY

```bash
php artisan key:generate
```

## 9. БД и сиды

```bash
php artisan migrate --seed --force
php artisan cars:seed-demo
```

## 10. Первый импорт реальных данных

```bash
php artisan cars:import-sitemap
php artisan cars:scrape-batch
php artisan cars:scrape-batch
php artisan cars:scrape-batch
```

## 11. Web root

У домена web root должен смотреть на директорию:

```text
/home/USERNAME/your-project/public
```

## 12. Права на запись

```bash
chmod -R 775 storage bootstrap/cache
```

## 13. Cron

### Batch-парсинг раз в час

```cron
0 * * * * php /home/USERNAME/your-project/artisan cars:scrape-batch >> /home/USERNAME/cars_scrape.log 2>&1
```

### Обновление sitemap раз в сутки

```cron
15 3 * * * php /home/USERNAME/your-project/artisan cars:import-sitemap >> /home/USERNAME/cars_sitemap.log 2>&1
```

## 14. Проверка после выкладки

1. Открой `https://YOUR_DOMAIN.TLD/login`
2. Войди: `admin / admin123`
3. Проверь список машин
4. Открой детальную карточку
5. Убедись, что после `cars:scrape-batch` в списке появляются реальные машины

## 15. Диагностика

### 500 / белый экран

```bash
tail -n 100 storage/logs/laravel.log
```

### Не работают стили или JS
Проверь, что существует `public/build/`.

### Ошибка БД
Проверь `.env` и доступы к MySQL.

### JWT ошибки
Проверь `JWT_SECRET` и при необходимости повторно выполни команды Laravel.
