# Старт за 10–15 минут

1. Создай MySQL-базу в Hostland.
2. Загрузи проект в `/home/USERNAME/your-project`.
3. Скопируй `.env.example` в `.env` и заполни:
   - `APP_URL=https://YOUR_DOMAIN.TLD`
   - `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`
   - `JWT_SECRET`
4. По SSH выполни:

```bash
cd /home/USERNAME/your-project
php ~/composer.phar install --no-dev --optimize-autoloader
npm install
npm run build
php artisan key:generate
php artisan migrate --seed --force
php artisan cars:import-sitemap
php artisan cars:scrape-batch
```

5. В панели хостинга проверь, что web root домена указывает на `public/`.
6. Включи cron:

```cron
0 * * * * php /home/USERNAME/your-project/artisan cars:scrape-batch >> /home/USERNAME/cars_scrape.log 2>&1
15 3 * * * php /home/USERNAME/your-project/artisan cars:import-sitemap >> /home/USERNAME/cars_sitemap.log 2>&1
```

7. Открой `https://YOUR_DOMAIN.TLD/login` и войди:
   - `admin`
   - `admin123`
