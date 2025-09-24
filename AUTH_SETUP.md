# Authentication System Setup

This Laravel application now includes a fully dynamic authentication system with both user and admin functionality.

## Features

### User Authentication
- User registration with validation
- User login with "Remember me" option
- Password confirmation during registration
- Form validation with error messages
- Session management

### Admin Authentication
- Separate admin login system
- Admin-only dashboard
- Admin profile management
- Admin middleware protection
- User statistics and management

### Dynamic Navigation
- Navigation changes based on authentication status
- Admin users see admin dashboard link
- Authenticated users see welcome message and logout button
- Guest users see login/register links

## Setup Instructions

### 1. Run Migrations
```bash
php artisan migrate
```

### 2. Seed the Database
```bash
php artisan db:seed
```

This will create:
- Admin user: `admin@minimalastbakers.com` / `admin123`
- Test user: `user@minimalastbakers.com` / `user123`

### 3. Test the System

#### User Registration/Login
1. Visit `/register` to create a new user account
2. Visit `/login` to login with existing credentials
3. After login, you'll see a personalized navigation bar

#### Admin Login
1. Visit `/admin/login` to access admin login
2. Use admin credentials: `admin@minimalastbakers.com` / `admin123`
3. Access admin dashboard at `/admin/dashboard`
4. Manage admin profile at `/admin/profile`

## File Structure

### Controllers
- `app/Http/Controllers/AuthController.php` - Handles all authentication logic
- `app/Http/Controllers/AdminController.php` - Handles admin-specific functionality

### Middleware
- `app/Http/Middleware/AdminMiddleware.php` - Protects admin routes

### Models
- `app/Models/User.php` - Updated with `is_admin` field

### Views
- `resources/views/auth/login.blade.php` - User login form
- `resources/views/auth/register.blade.php` - User registration form
- `resources/views/auth/admin-login.blade.php` - Admin login form
- `resources/views/admin/dashboard.blade.php` - Admin dashboard
- `resources/views/admin/profile.blade.php` - Admin profile management
- `resources/views/layouts/master.blade.php` - Updated with dynamic navigation

### Database
- Migration: `add_is_admin_to_users_table.php` - Adds admin flag to users
- Seeder: `AdminUserSeeder.php` - Creates test users

## Security Features

- CSRF protection on all forms
- Password hashing
- Input validation
- Admin-only route protection
- Session management
- Remember me functionality

## Customization

You can customize the authentication system by:
- Modifying validation rules in controllers
- Updating form styling in CSS
- Adding additional user fields
- Creating more admin functionality
- Adding email verification
- Implementing password reset functionality
