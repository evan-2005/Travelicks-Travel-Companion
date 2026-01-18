# 🏖️ Travelicks - Travel Booking Platform

A modern travel booking platform built with Laravel and Vue.js, allowing users to browse, book, and manage vacation rental properties.

![Home Page](screenshots/01-home-page.png)
*Browse beautiful vacation rentals from around the world*

## 📋 Table of Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [Configuration](#configuration)
- [Database Setup](#database-setup)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **User Authentication** - Secure registration, login with Laravel Fortify
- **Two-Factor Authentication** - Enhanced security for user accounts
- **Property Listings** - Browse properties by location, category, and amenities
- **Advanced Search** - Filter by guest count, rooms, bathrooms, and price
- **Booking System** - Reserve properties with date range selection
- **Reservation Management** - View and manage your bookings
- **Owner Dashboard** - Property owners can list and manage their properties
- **Email Notifications** - Automated emails for bookings and confirmations
- **Responsive Design** - Mobile-friendly interface with Tailwind CSS
- **Admin Panel** - Administrative controls for managing the platform

## 📸 Screenshots

### Home Page
![Home Page](screenshots/01-home-page.png)
*Browse through featured properties and search by location*

### Property Listing
![Property Listings](screenshots/02-property-listing.png)
*View detailed property information including amenities, photos, and pricing*

### Booking Interface
![Booking Interface](screenshots/03-booking-interface.png)
*Select dates and complete your reservation with ease*

### User Dashboard
![User Dashboard](screenshots/04-user-dashboard.png)
*Manage your bookings, view trip details, and access your profile*

### Property Management
![Property Management](screenshots/05-property-management.png)
*Property owners can add, edit, and manage their listings*

### Admin Dashboard
![Admin Dashboard](screenshots/06-admin-dashboard.png)
*Administrative controls for managing users, properties, and reservations*

## 🛠️ Technology Stack

### Backend
- **Laravel 10.x** - PHP Framework
- **MySQL** - Database
- **Laravel Fortify** - Authentication
- **Laravel Jetstream** - Application scaffolding
- **Spatie Laravel Permission** - Role & permission management

### Frontend
- **Vue.js 3** - JavaScript framework
- **Inertia.js** - Modern monolith architecture
- **Tailwind CSS** - Utility-first CSS framework

### Additional Tools
- **Faker** - Test data generation
- **Laravel Sanctum** - API authentication
- **Vite** - Frontend build tool

## 📦 Installation

### Prerequisites

- PHP 8.1 or higher
- Composer
- Node.js & NPM
- MySQL 5.7 or higher

### Steps

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/travelicks.git
cd travelicks
```

2. **Install PHP dependencies**
```bash
composer install
```

3. **Install JavaScript dependencies**
```bash
npm install
```

4. **Create environment file**
```bash
cp .env.example .env
```

5. **Generate application key**
```bash
php artisan key:generate
```

6. **Configure your database in `.env`**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=travelicks
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

7. **Run migrations and seeders**
```bash
php artisan migrate --seed
```

8. **Build frontend assets**
```bash
npm run dev
```

9. **Start the development server**
```bash
php artisan serve
```

Visit `http://localhost:8000` in your browser.

## ⚙️ Configuration

### Email Configuration

Configure email settings in `.env` for booking notifications:

```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=noreply@travelicks.com
MAIL_FROM_NAME="${APP_NAME}"
```

### Storage Configuration

Link storage for property images:

```bash
php artisan storage:link
```

## 🗄️ Database Setup

### Seeders

The project includes several seeders to populate initial data:

- **UserSeeder** - Creates test users
- **CategorySeeder** - Property categories (Beach, Mountain, City, etc.)
- **LocationSeeder** - Available locations/countries
- **StateSeeder** - States/regions
- **ListingSeeder** - Sample property listings
- **ListingImagesSeeder** - Property images

Run all seeders:
```bash
php artisan db:seed
```

Or run individual seeders:
```bash
php artisan db:seed --class=CategorySeeder
```

## 🎯 Usage

### User Roles

1. **Guest** - Browse properties, view details
2. **Registered User** - Make reservations, manage bookings
3. **Property Owner** - List properties, manage listings
4. **Admin** - Full platform management access

### Key Functionalities

#### For Travelers
1. Search for properties by location
2. Filter by amenities (rooms, bathrooms, guests)
3. View property details and images
4. Book properties for specific dates
5. Manage reservations in dashboard

#### For Property Owners
1. Create and publish listings
2. Set pricing and availability
3. Upload property images
4. Receive booking notifications
5. Manage reservation requests

#### For Administrators
1. Manage all users and properties
2. Review and moderate listings
3. Handle disputes and support tickets
4. Generate platform analytics

## 📁 Project Structure

```
travelicks/
├── app/
│   ├── Actions/Fortify/         # Authentication actions
│   ├── Casts/                   # Custom model casts
│   ├── Http/
│   │   ├── Controllers/         # Application controllers
│   │   ├── Requests/            # Form request validators
│   │   └── Resources/           # API resources
│   ├── Models/                  # Eloquent models
│   ├── Notifications/           # Email & notification classes
│   └── Services/                # Business logic services
├── database/
│   ├── factories/               # Model factories
│   ├── migrations/              # Database migrations
│   └── seeders/                 # Database seeders
├── public/                      # Public assets & entry point
├── resources/
│   ├── js/
│   │   ├── Components/          # Vue components
│   │   ├── Helpers/             # JavaScript utilities
│   │   └── Pages/               # Inertia pages
│   └── views/                   # Blade templates
├── routes/
│   ├── api.php                  # API routes
│   ├── channels.php             # Broadcasting channels
│   ├── console.php              # Console commands
│   └── web.php                  # Web routes
└── storage/                     # Logs, cache, uploads
```

## 🔌 API Endpoints

### Authentication
```
POST   /register              # Register new user
POST   /login                 # Login user
POST   /logout                # Logout user
POST   /password/reset        # Request password reset
```

### Listings
```
GET    /api/listings          # Get all listings
GET    /api/listings/{id}     # Get single listing
POST   /api/listings          # Create listing (auth)
PUT    /api/listings/{id}     # Update listing (auth)
DELETE /api/listings/{id}     # Delete listing (auth)
```

### Reservations
```
GET    /api/reservations      # Get user reservations (auth)
POST   /api/reservations      # Create reservation (auth)
GET    /api/reservations/{id} # Get reservation details (auth)
DELETE /api/reservations/{id} # Cancel reservation (auth)
```

### Locations
```
GET    /api/locations         # Get all locations
GET    /api/locations/{id}    # Get location details
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style

- Follow PSR-12 for PHP code
- Use ESLint configuration for JavaScript
- Write meaningful commit messages
- Add tests for new features

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Laravel community for the amazing framework
- Vue.js team for the progressive framework
- Tailwind CSS for the utility-first CSS framework
- All contributors who have helped shape this project

## 📧 Contact

For questions or support, please open an issue on GitHub or contact the maintainers.

---

**Built with ❤️ using Laravel & Vue.js**
