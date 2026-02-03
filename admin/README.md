# Admin Panel Documentation

## Overview
The Admin Panel is a comprehensive backend management system for the eCommerce site. It provides administrators with complete control over all aspects of the online store, including products, orders, customers, shipping, and website content.

## Core Functionalities

### 1. **Dashboard** (`index.php`)
The admin dashboard displays key business metrics and performance indicators at a glance:
- **Total Products**: Number of items available in inventory
- **Pending Orders**: Orders awaiting confirmation or processing
- **Completed Orders**: Successfully processed orders
- **Completed Shipping**: Orders that have been shipped
- **Pending Shippings**: Orders ready to ship but not yet dispatched
- **Active Customers**: Count of registered and active customers
- **Newsletter Subscribers**: Email subscribers for marketing campaigns

### 2. **Shop Settings Management**
Configure core shop parameters and product attributes:

#### Categories (3-Level Hierarchy)
- **Top-Level Categories**: Main product categories (e.g., Electronics, Clothing)
  - `top-category.php` - View all categories
  - `top-category-add.php` - Add new category
  - `top-category-edit.php` - Modify existing category
  - `top-category-delete.php` - Remove category

- **Mid-Level Categories**: Subcategories under top-level categories
  - `mid-category.php`, `mid-category-add.php`, `mid-category-edit.php`, `mid-category-delete.php`

- **End-Level Categories**: Final product subcategories
  - `end-category.php`, `end-category-add.php`, `end-category-edit.php`, `end-category-delete.php`

#### Product Attributes
- **Sizes**: Define available product sizes
  - `size.php`, `size-add.php`, `size-edit.php`, `size-delete.php`

- **Colors**: Manage product color options
  - `color.php`, `color-add.php`, `color-edit.php`, `color-delete.php`

#### Shipping Configuration
- **Countries**: Add/manage countries for shipping
  - `country.php`, `country-add.php`, `country-edit.php`, `country-delete.php`

- **Shipping Costs**: Set shipping rates per country
  - `shipping-cost.php` - View all shipping costs
  - `shipping-cost-edit.php` - Update shipping rates

### 3. **Product Management** (`product.php`)
Complete product lifecycle management:
- **Add Products**: `product-add.php` - Create new products with details, descriptions, pricing
- **Edit Products**: `product-edit.php` - Modify existing product information
- **Delete Products**: `product-delete.php` - Remove products from inventory
- **Photo Management**:
  - `photo-add.php` - Add product images
  - `photo-edit.php` - Modify image details
  - `photo-delete.php` - Remove images
  - `product-other-photo-delete.php` - Remove additional product photos

### 4. **Order Management** (`order.php`)
Track and manage customer orders:
- **View Orders**: Display all customer orders with status information
- **Change Order Status**: `order-change-status.php` - Update payment and shipping status
- **Delete Orders**: `order-delete.php` - Remove completed or cancelled orders
- **Order Details**: View order items, customer information, and payment status

### 5. **Shipping Management**
Monitor and update shipping information:
- **Change Shipping Status**: `shipping-change-status.php` - Mark orders as shipped, delivered, etc.
- **Manage Costs**: Configure shipping rates and delivery locations

### 6. **Customer Management** (`customer.php`)
Administer customer accounts and interactions:
- **View Customers**: Display all registered customers
- **Change Customer Status**: `customer-change-status.php` - Activate/deactivate customer accounts
- **Delete Customers**: `customer-delete.php` - Remove customer records
- **Customer Messages**: `customer-message.php` - View and respond to customer inquiries

### 7. **Content Management**

#### Sliders / Banners
Manage homepage promotional content:
- `slider.php` - View all sliders
- `slider-add.php` - Create new promotional slides
- `slider-edit.php` - Update existing slides
- `slider-delete.php` - Remove slides

#### FAQ Section
- `faq.php` - View frequently asked questions
- `faq-add.php` - Add new FAQ entries
- `faq-edit.php` - Update FAQ content
- `faq-delete.php` - Delete FAQ items

#### Services
List benefits and features offered:
- `service.php` - Manage services
- `service-add.php` - Add new services
- `service-edit.php` - Update services
- `service-delete.php` - Remove services

#### Pages/Content
- `page.php` - Manage static pages (About, Contact, Terms, etc.)

### 8. **Subscriber Management** (`subscriber.php`)
Email marketing and newsletter functions:
- **View Subscribers**: Display newsletter subscribers
- **Export to CSV**: `subscriber-csv.php` - Generate subscriber list for email campaigns
- **Delete Subscribers**: `subscriber-delete.php` - Remove inactive subscribers
- **Remove on Request**: `subscriber-remove.php` - Handle unsubscribe requests

### 9. **Website Configuration**

#### Settings (`settings.php`)
Global website configuration:
- Website name and description
- Contact information
- Email settings
- Logo and branding

#### Social Media (`social-media.php`)
Configure social media links and integration

#### Language Settings (`language.php`)
Multi-language support configuration

### 10. **User Management**
- **Profile Editing**: `profile-edit.php` - Admin can edit their own profile
- **Authentication**: `login.php` - Admin login with session management
- **Logout**: `logout.php` - Secure session termination

## Technical Features

### Security
- **Session Management**: User authentication and session validation in `header.php`
- **CSRF Protection**: `inc/CSRF_Protect.php` - Prevents cross-site request forgery attacks
- **Database Prepared Statements**: All queries use PDO prepared statements to prevent SQL injection

### Frontend Libraries
- **Bootstrap**: Responsive UI framework
- **Font Awesome & Ionicons**: Icon library
- **AdminLTE**: Admin dashboard template
- **DataTables**: Interactive data table functionality
- **Select2**: Enhanced select elements
- **Summernote**: Rich text editor for content
- **jQuery & jQuery UI**: Interactive elements

### Database Integration
- Uses `inc/config.php` for database connection
- Uses `inc/functions.php` for common utility functions
- Helper functions: `get-mid-category.php`, `get-end-category.php` for AJAX category loading

## File Structure
```
admin/
├── index.php                    (Dashboard)
├── header.php                   (Navigation & layout)
├── footer.php                   (Footer template)
├── login.php                    (Authentication)
├── logout.php                   (Session termination)
├── inc/                         (Core includes)
│   ├── config.php              (Database config)
│   ├── functions.php           (Utility functions)
│   └── CSRF_Protect.php        (Security)
├── css/                         (Styling)
├── js/                          (JavaScript functionality)
├── [Feature]-[action].php       (Feature pages)
└── style.css                    (Custom styles)
```

## How It Powers the Site

The Admin Panel is the **central control hub** that allows administrators to:

1. **Attract Customers** - Create compelling product displays with sliders and banners
2. **Organize Inventory** - Categorize products efficiently with the 3-level category system
3. **Process Sales** - Manage orders from placement to delivery
4. **Build Trust** - Manage FAQs, services, and customer communications
5. **Build Community** - Manage newsletters and subscriber engagement
6. **Optimize Operations** - Configure shipping, pricing, and website settings
7. **Scale Business** - Add/remove products and manage inventory capacity
8. **Maintain Quality** - Monitor and manage customer accounts and interactions

## User Access
- **Admin Login Email**: admin@mail.com
- **Admin Login Password**: Password@123
- **Access URL**: `/admin/login.php`

## System Requirements
- PHP 5.6+ (Recommended 7.4)
- MySQL/MariaDB database
- PDO PHP extension
- Session support enabled
