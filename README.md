STEFA Product Backend

Laravel REST API for **STEFA**, an online shop for leather watch straps. It handles login, products,
categories, orders, reviews, notifications and the admin tools that the STEFA web pages use.

- Full project copy: https://github.com/casiken123-cyber/my-first-app

Features
- Customer and admin accounts with token login (Laravel Sanctum). API tokens expire after 24 hours.
- Products with strap details: lug width, leather type, colour, buckle, length and quick-release bars.
- Image upload for products (JPG, PNG or WEBP, up to 2 MB) and customer avatars.
- Categories. Renaming a category also updates its products.
- Orders with shipping details and a payment method, and status updates (pending, processing, completed, cancelled).
- Stock is checked when an order is placed. Products with 5 units or fewer count as low stock.
- Reviews: one review per purchase, which customers can edit or delete. Admins can remove reviews.
- Delivery notices sent to customers when an order changes, plus custom messages from the admin.
- Admin statistics for the dashboard and the sales report.

Technologies
- PHP and Laravel 13
- Laravel Sanctum for API tokens
- SQLite database, with Eloquent models and migrations
- PHPUnit tests (`php artisan test`)

Requirements
- PHP and Composer (the PHP version Laravel 13 needs, see `composer.json`)
- Node.js and npm, to build the page assets
- On Windows, Laravel Herd is the easiest way to serve the project at `http://my-first-app.test`


Then set `APP_URL` in `.env` to the address that serves the project, for example `http://my-first-app.test`.
The database is SQLite (`database/database.sqlite`), so no database server is needed.
To serve it without Herd, run `php artisan serve`.

Admin accounts are stored in the `admins` table (name, email, password, role). Create the first admin
with your seeder or with `php artisan tinker`.

## Main API endpoints
All paths start with `/api`. Admin endpoints need an admin token in the header `Authorization: Bearer <token>`.
Run `php artisan route:list --path=api` for the full list.

| Area | Endpoints |
|---|---|
| Admin login and logout | `POST /admin/login`, `POST /logout` |
| Products | `GET /products` (paginated, 15 per page), `GET /products/{id}`, `POST /products`, `PUT /products/{id}`, `DELETE /products/{id}` |
| Categories | `GET /categories`, `POST /categories`, `PUT /categories/{id}`, `DELETE /categories/{id}` |
| Admin dashboard | `GET /admin/stats` |
| Users (admin) | `GET /admin/users`, `PUT /admin/users/{id}`, `DELETE /admin/users/{id}` |
| Admin accounts | `GET /admins`, `POST /admins`, `PUT /admins/{id}`, `DELETE /admins/{id}` |
| Orders (admin) | `GET /admin/orders`, `PUT /admin/orders/{id}`, `DELETE /admin/orders/{id}`, `POST /admin/orders/{id}/notify` |
| Reviews | `POST /reviews`, `GET /admin/reviews`, `DELETE /admin/reviews/{id}` |
| Customer account | `GET /profile`, `GET /notices` |

Sending a product with an image uses a multipart form. To update, send a `POST` with `_method=PUT`.

## Database
Main tables: `users`, `admins`, `categories`, `products`, `orders`, `order_items`, `reviews`, `notices`
and `personal_access_tokens`.

- A user places many orders. An order has many order items, and each item refers to a product.
- An admin can manage many products and orders. The link is optional, and it is set to null if the admin is deleted.
- A user writes reviews on products, one review per purchase.
- A notice belongs to a user and can refer to an order.
- `products.category` stores the category name as text. It is not a foreign key.

## Team
- Leader: Ken A. Casiño
- Members: Junvelle Cortel, Reynaldo Arnado, Orlan Yamot, Kent Kyle Dag-on, Joven Tolentino
