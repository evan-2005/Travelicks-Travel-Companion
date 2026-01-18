# 🚀 Quick Setup Guide

This guide will help you get Travelicks up and running in minutes.

## Prerequisites Checklist

Before you begin, ensure you have:

- [ ] PHP 8.1 or higher installed
- [ ] Composer installed
- [ ] Node.js (v16+) and NPM installed
- [ ] MySQL 5.7+ or MariaDB installed
- [ ] Git installed

## Quick Start (5 minutes)

### 1. Clone and Install

```bash
# Clone the repository
git clone https://github.com/yourusername/travelicks.git
cd travelicks

# Install PHP dependencies
composer install

# Install JavaScript dependencies
npm install
```

### 2. Environment Setup

```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### 3. Configure Database

Edit `.env` file and update database credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=travelicks
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### 4. Create Database

```bash
# Login to MySQL
mysql -u root -p

# Create database
CREATE DATABASE travelicks;
exit;
```

### 5. Run Migrations and Seeders

```bash
# Run migrations
php artisan migrate

# Seed database with sample data
php artisan db:seed
```

### 6. Link Storage

```bash
php artisan storage:link
```

### 7. Build Frontend

```bash
# Development build with hot reload
npm run dev

# Or production build
npm run build
```

### 8. Start Server

```bash
# In a new terminal
php artisan serve
```

Visit: **http://localhost:8000**

## Default Credentials

After seeding, you can login with:

**Admin User:**
- Email: admin@travelicks.com
- Password: password

**Regular User:**
- Email: user@travelicks.com
- Password: password

**Property Owner:**
- Email: owner@travelicks.com
- Password: password

## Common Issues

### Issue: Database Connection Error

**Solution:**
1. Verify MySQL is running
2. Check database credentials in `.env`
3. Ensure database exists

### Issue: npm install fails

**Solution:**
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

### Issue: Permission denied errors

**Solution:**
```bash
# Fix storage and cache permissions
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache
```

### Issue: Vite manifest not found

**Solution:**
```bash
# Build assets
npm run build

# Or run dev server
npm run dev
```

## Optional Configuration

### Email Testing with Mailtrap

1. Sign up at [Mailtrap.io](https://mailtrap.io)
2. Get SMTP credentials
3. Update `.env`:

```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
```

### Queue Workers (Optional)

For background jobs and notifications:

```bash
php artisan queue:work
```

### Redis Cache (Optional)

```bash
# Install Redis
# Update .env
CACHE_DRIVER=redis
QUEUE_CONNECTION=redis
```

## Development Tools

### Run Tests

```bash
php artisan test
```

### Code Formatting

```bash
# Format PHP code
./vendor/bin/pint

# Format JavaScript
npm run lint
```

### Clear Caches

```bash
php artisan cache:clear
php artisan config:clear
php artisan route:clear
php artisan view:clear
```

## Production Deployment

For production deployment:

1. Set `APP_ENV=production` and `APP_DEBUG=false`
2. Run `php artisan config:cache`
3. Run `php artisan route:cache`
4. Run `php artisan view:cache`
5. Run `npm run build`
6. Set up supervisor for queue workers
7. Configure web server (Nginx/Apache)

## Need Help?

- Check the [README.md](README.md) for detailed documentation
- Review [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines
- Open an issue on GitHub
- Check Laravel documentation: https://laravel.com/docs

---

Happy coding! 🎉
