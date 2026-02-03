# AI Prompt: Build an eCommerce Admin Dashboard

## Strong, Comprehensive Prompt for AI-Assisted Development

---

### **PROMPT TO GIVE TO ANOTHER AI:**

---

I need you to build a complete **eCommerce Admin Dashboard** system with the following comprehensive specifications:

## **Dashboard Requirements**

### **1. Admin Dashboard Homepage**
Create a dashboard landing page that displays real-time key performance indicators (KPIs) using database queries:
- Total number of products in inventory
- Number of pending orders awaiting processing
- Number of completed orders 
- Number of orders with completed shipping
- Number of orders pending shipment (payment complete but not shipped)
- Count of active/verified registered customers
- Count of newsletter email subscribers
- Display these metrics in colorful info boxes/cards with icons (use color coding: blue for products, red for pending orders, green for completed orders, aqua for shipped, orange for pending shipments, etc.)
- Load all metrics via database queries on page load

### **2. Authentication & Authorization System**
- Implement secure admin login functionality
- Use session management to track logged-in admin users
- Implement CSRF protection on all forms
- Automatically redirect non-authenticated users to login page
- Create a logout function that destroys sessions
- Admin profile editing capability with photo upload
- Display logged-in admin name and photo in the top navbar

### **3. Sidebar Navigation Menu**
Create a responsive sidebar navigation with the following menu items and submenus:
- **Dashboard**: Link to main dashboard
- **Website Settings**: Global configuration for the website
- **Shop Settings** (expandable submenu):
  - Sizes: Add/Edit/Delete product sizes
  - Colors: Add/Edit/Delete product colors
  - Countries: Add/Edit/Delete shipping countries
  - Shipping Cost: Set shipping rates per country
  - Top Level Categories: Manage main product categories
  - Mid Level Categories: Manage subcategories
  - End Level Categories: Manage final product categories
- **Product Management**: Add/Edit/Delete products with images and descriptions
- **Order Management**: View, filter, and manage all customer orders
- **Manage Sliders**: Create promotional banners/carousel slides
- **Services**: Add/Edit/Delete featured services displayed on site
- **FAQ**: Manage frequently asked questions section
- **Registered Customers**: View, deactivate, or delete customer accounts
- **Page Settings**: Configure static pages (About, Contact, Terms, etc.)
- **Social Media**: Configure social media links and integration
- **Subscriber Management**: Export newsletters subscribers to CSV, manage unsubscribes

### **4. Product Management System**
- Create a product listing page showing all products in a data table with searchable/sortable columns
- Add product form with fields: 
  - Product name and SKU
  - Product description (use WYSIWYG editor like Summernote)
  - Price and discount price
  - Multiple category selection (Top → Mid → End level)
  - Size and color variants
  - Stock quantity
  - Product images (main and gallery images)
  - Meta tags and SEO description
- Edit product page with pre-filled information
- Delete products with confirmation
- Manage product photos: Upload, edit, and delete multiple images per product
- AJAX-based category dropdown: When top category is selected, mid-level categories auto-populate, then end-level updates

### **5. Category Management (3-Level Hierarchy)**
- **Top-Level Categories** (e.g., Electronics, Clothing, Home):
  - List view with all top categories
  - Add new category with name and slug
  - Edit category details
  - Delete category (with dependency check)
- **Mid-Level Categories** (e.g., Men, Women under Clothing):
  - Dependent on top-level categories
  - List showing parent category
  - Add, edit, delete functionality
- **End-Level Categories** (e.g., T-Shirts, Jeans):
  - Dependent on mid-level categories
  - Complete CRUD operations
- Use AJAX for dependent dropdown loading via `get-mid-category.php` and `get-end-category.php`

### **6. Product Attributes Management**
- **Sizes Table**:
  - Add sizes (Small, Medium, Large, XL, etc.)
  - Edit size names and specifications
  - Delete sizes
- **Colors Table**:
  - Add color variants with hex codes or names
  - Edit color information
  - Delete colors
  - Display color preview

### **7. Shipping Configuration**
- **Countries Management**:
  - Add countries for shipping destinations
  - Edit country information
  - Delete countries
  - List all active shipping destinations
- **Shipping Costs Table**:
  - Display shipping rates for each country
  - Edit shipping cost per country
  - Calculate total cost based on product weight and destination

### **8. Order Management System**
- Display all customer orders in a comprehensive data table
- Show order details: Order ID, Customer name, Order date, Total amount, Payment status
- View detailed order information: Items, quantities, prices, addresses
- Change order payment status: Pending → Completed → Cancelled (with database update)
- Change shipping status: Processing → Shipped → Delivered → Failed
- Delete completed orders
- Filter orders by status
- Export order data if needed

### **9. Customer Management**
- List all registered customers in a data table
- Show customer information: Name, Email, Phone, Registration date, Status
- View customer details and order history
- Deactivate/Activate customer accounts (change account status)
- Delete customer records
- View customer messages/inquiries

### **10. Content Management**

#### **Sliders/Banners**:
- Create promotional slides for homepage carousel
- Add slider with image, heading, description, and CTA button link
- Edit slider content and images
- Delete sliders
- Set slider display order

#### **FAQ Section**:
- Add frequently asked questions
- Include question text and detailed answer (WYSIWYG editor)
- Edit FAQ entries
- Delete FAQs
- Group by category if needed

#### **Services**:
- List services displayed on website (e.g., "Free Shipping", "Easy Returns")
- Add service with icon, title, and description
- Edit service details
- Delete services

#### **Pages**:
- Manage static pages: About Us, Contact Us, Privacy Policy, Terms & Conditions
- Use WYSIWYG editor for page content
- Edit page SEO metadata

### **11. Newsletter Subscriber Management**
- List all active newsletter subscribers
- Display subscriber email, subscription date, and status
- Export subscribers to CSV file for email campaigns
- Delete inactive subscribers
- Handle unsubscribe requests

### **12. Website Settings**
- Configure global settings: Website name, tagline, description
- Set contact information: Phone, email, address
- Logo and favicon upload
- Email configuration for system notifications
- Default currency and tax rate settings
- Enable/disable features (e.g., customer reviews, wishlist)

### **13. Social Media Integration**
- Store links to: Facebook, Twitter, Instagram, LinkedIn, YouTube, Pinterest
- Display social media icons on website
- Allow enabling/disabling of social media links

### **14. Language/Multi-Language Support**
- Set default language
- Manage multiple language translations (if needed)

---

## **Technical Implementation Requirements**

### **Frontend Stack**:
- HTML5 with responsive design
- CSS3 + Bootstrap 4/5 for responsive layout
- jQuery for interactivity
- AJAX for dynamic category loading and form submissions
- Data Tables plugin for sortable/searchable data tables
- Select2 or similar for enhanced dropdowns
- Summernote or TinyMCE for WYSIWYG editor
- Font Awesome or similar for icons
- AdminLTE template for admin panel styling (optional but recommended)

### **Backend Stack**:
- PHP 7.4+ (or compatible version)
- MySQL/MariaDB database
- PDO for database abstraction and prepared statements (PREVENT SQL INJECTION)
- Session management for authentication
- Form validation on both client and server side

### **Security Features**:
- CSRF token protection on all forms
- Password hashing for admin login
- SQL injection prevention via prepared statements
- XSS protection with proper output escaping
- File upload validation (type, size constraints)
- Session timeout after inactivity
- HTTPS support recommendation

### **Database Design**:
- Create tables for: products, categories (top/mid/end), orders, customers, sizes, colors, countries, shipping_costs, sliders, FAQs, services, pages, subscribers, admin_users
- Use proper relationships and foreign keys
- Index frequently queried columns for performance

### **Responsive Design**:
- Mobile-friendly admin interface
- Collapsible sidebar for small screens
- Touch-friendly buttons and controls
- Responsive data tables with horizontal scroll on mobile

---

## **File Structure Expected**:
```
admin/
├── index.php                         (Dashboard)
├── header.php                        (Navigation & layout)
├── footer.php                         (Footer template)
├── login.php                          (Login form)
├── logout.php                         (Session termination)
├── 
├── [feature]-[action].php            (Standardized naming:)
│   ├── product.php                  (List products)
│   ├── product-add.php              (Add product)
│   ├── product-edit.php             (Edit product)
│   ├── product-delete.php           (Delete product)
│   ├── order.php                    (List orders)
│   ├── order-change-status.php      (Update order status)
│   ├── customer.php                 (List customers)
│   ├── [similar pattern for all features]
│   │
├── inc/
│   ├── config.php                   (Database configuration)
│   ├── functions.php                (Reusable functions)
│   ├── CSRF_Protect.php            (CSRF token handling)
│   │
├── ajax/
│   ├── get-mid-category.php        (Return mid-categories for AJAX)
│   ├── get-end-category.php        (Return end-categories for AJAX)
│   │
├── css/
│   └── style.css                    (Custom styles)
├── js/
│   └── script.js                    (Custom JavaScript)
├── img/                             (Admin images)
└── uploads/                         (Product images & uploads)
```

---

## **Key Features Summary**:
✓ Real-time KPI dashboard with database metrics  
✓ Secure admin authentication with session management  
✓ 3-level hierarchical category system  
✓ Complete product CRUD with image management  
✓ Order tracking and status management  
✓ Customer account management  
✓ Content management (sliders, FAQ, services, pages)  
✓ Newsletter subscriber management  
✓ Shipping and shipping cost configuration  
✓ Website settings and social media management  
✓ CSRF protection and prepared statements for security  
✓ WYSIWYG editors for rich content  
✓ Responsive admin interface  
✓ Data table sorting/filtering  
✓ AJAX-powered category loading  

---

## **Deliverables Expected**:
1. A fully functional admin panel that can be deployed immediately
2. All files properly organized with standardized naming conventions
3. Database queries that work efficiently
4. Clean, documented, maintainable code
5. Working forms with proper validation
6. Responsive design that works on desktop and mobile
7. Security best practices implemented throughout
8. Ready-to-use admin interface without additional configuration

---

## **Optional Enhancements** (if you want to go further):
- Analytics charts (sales trends, popular products)
- Inventory alerts for low stock items
- Bulk actions (bulk edit, bulk delete)
- Activity logs and audit trails
- Admin user roles and permissions (multiple admin accounts with different access levels)
- Email notifications for new orders
- Customer reviews/ratings management
- Discount coupons management
- Return/refund requests management
- Backup and restore functionality

---

**End of Prompt**

---

## Usage Instructions:
1. Copy the entire prompt above
2. Paste it into your chosen AI (ChatGPT, Claude, Copilot, etc.)
3. Ask the AI to build the admin dashboard with those specifications
4. The AI should generate all necessary PHP, HTML, CSS, and JavaScript files
5. You can request clarifications on specific features
6. Once complete, test thoroughly before deploying to production

