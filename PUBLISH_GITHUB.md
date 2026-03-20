# Публикация проекта на GitHub

## 1. Создать новый публичный репозиторий

Пример:
- Repository name: `carsensor-dashboard-test`
- Visibility: `Public`

## 2. Выполнить команды в корне проекта

```bash
git init
git branch -M main
git add .
git commit -m "Initial commit: CarSensor dashboard"
git remote add origin https://github.com/YOUR_USERNAME/carsensor-dashboard-test.git
git push -u origin main
```

## 3. Что добавить в описание репозитория

> Laravel + React dashboard for CarSensor scraping with JWT auth, filters, pagination, detail pages and hourly batch updates.
