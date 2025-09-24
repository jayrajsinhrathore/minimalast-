# Product Like Feature Setup

This Laravel application now includes a complete product like functionality that's only available to authenticated users.

## Features

### 🔐 Authentication Required
- Only logged-in users can like products
- Guest users see "Login to Like" prompts
- Like buttons are hidden for non-authenticated users

### ❤️ Like Functionality
- Toggle like/unlike products with AJAX
- Real-time like count updates
- Visual feedback with heart icons
- Persistent like state across page refreshes

### 📊 User Experience
- Liked products page for authenticated users
- Like count display on each product
- Smooth animations and loading states
- Responsive design for mobile devices

## Database Structure

### Products Table
- `id` - Primary key
- `name` - Product name
- `description` - Product description
- `price` - Product price (decimal)
- `image` - Product image path
- `category` - Product category (bread, cake, pastry)
- `slug` - URL-friendly product identifier
- `is_bestseller` - Boolean flag for bestseller products
- `likes_count` - Cached count of likes
- `created_at`, `updated_at` - Timestamps

### Likes Table
- `id` - Primary key
- `user_id` - Foreign key to users table
- `product_id` - Foreign key to products table
- `created_at`, `updated_at` - Timestamps
- Unique constraint on `user_id` and `product_id`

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
- Sample products with categories and pricing
- Admin and test user accounts

### 3. Test the Like Feature

#### For Guest Users:
1. Visit `/products` - you'll see "Login to Like" prompts
2. Click on any "Login to Like" button - redirects to login page

#### For Authenticated Users:
1. Login with test credentials:
   - Email: `user@minimalastbakers.com`
   - Password: `user123`
2. Visit `/products` - you'll see like buttons on all products
3. Click like buttons to toggle like/unlike
4. Visit `/liked-products` to see your liked products
5. Unlike products from the liked products page

## File Structure

### Models
- `app/Models/Product.php` - Product model with like relationships
- `app/Models/Like.php` - Like model for user-product relationships

### Controllers
- `app/Http/Controllers/ProductController.php` - Handles product display and like functionality

### Views
- `resources/views/pages/products.blade.php` - Updated with dynamic like buttons
- `resources/views/pages/liked-products.blade.php` - User's liked products page

### Database
- `database/migrations/create_products_table.php` - Products table structure
- `database/migrations/create_likes_table.php` - Likes table structure
- `database/seeders/ProductSeeder.php` - Sample product data

## API Endpoints

### GET /products
- Displays all products with like buttons for authenticated users
- Shows "Login to Like" prompts for guest users

### GET /products/{slug}
- Shows individual product details with like functionality

### POST /products/{id}/like
- Toggles like/unlike for a product
- Returns JSON response with updated like state and count
- Requires authentication

### GET /liked-products
- Shows user's liked products
- Requires authentication

## JavaScript Functionality

### Like Button Behavior
- AJAX requests to toggle like state
- Real-time UI updates
- Loading states during requests
- Error handling with user feedback

### Visual Feedback
- Heart icons (❤️) for like buttons
- Color changes when liked (red background)
- Like count updates in real-time
- Smooth transitions and hover effects

## Security Features

- CSRF protection on all like requests
- Authentication required for like functionality
- Input validation and error handling
- SQL injection protection through Eloquent ORM

## Customization

You can customize the like feature by:
- Modifying the like button styling in CSS
- Adding more like-related functionality (like notifications, etc.)
- Implementing like categories or tags
- Adding like analytics for admin users
- Creating like-based product recommendations
