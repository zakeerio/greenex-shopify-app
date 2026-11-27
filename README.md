<div align="center">

<img src="https://github.com/zakeerio.png" width="112" alt="Zahid Ali Keerio" />

# GreenEx Shopify App

**An embedded Shopify admin app that connects Shopify stores to the GreenEx logistics & fulfilment platform.**

[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![Shopify API](https://img.shields.io/badge/Shopify_API-2025--10-7AB55C?style=for-the-badge&logo=shopify&logoColor=white)](https://shopify.dev/docs/api)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)

[![GitHub last commit](https://img.shields.io/github/last-commit/zakeerio/greenex-shopify-app?style=flat-square&logo=github)](https://github.com/zakeerio/greenex-shopify-app/commits/master)
[![GitHub repo size](https://img.shields.io/github/repo-size/zakeerio/greenex-shopify-app?style=flat-square)](https://github.com/zakeerio/greenex-shopify-app)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](https://github.com/zakeerio/greenex-shopify-app/pulls)

[Overview](#-overview) · [Features](#-features) · [Architecture](#-architecture) · [Tech Stack](#-tech-stack) · [Getting Started](#-getting-started) · [Routes](#-routes) · [Author](#-author)

</div>

---

## 📖 Overview

**GreenEx Shopify App** is a Laravel 12 application that runs **inside the Shopify Admin** as an embedded app. It bridges a merchant's Shopify store with the **GreenEx logistics backend** — merchant onboarding, order syncing, shipment tracking, fulfilment preferences, and business KPIs all live in one Shopify-native dashboard.

The app uses the official Shopify OAuth flow, App Bridge, session-token-protected routes, and HMAC-verified webhooks. Orders can be reviewed in Shopify and pushed to GreenEx, while shipments and dashboard statistics are pulled from the GreenEx REST API using the merchant's access token.

> Built for merchants who want to manage **Shopify orders → courier fulfilment → delivery performance** without leaving the Shopify Admin.

### Who it is for

- **Shopify merchants** using GreenEx for order fulfilment and cash-on-delivery shipping.
- **Operations teams** that need one place to review orders, shipments, and delivery KPIs.
- **Developers** integrating Shopify with a logistics or courier backend.

---

## ✨ Features

| Area | Capability | Status |
| :--- | :--- | :---: |
| Shopify auth | OAuth install flow, offline access token, embedded App Bridge admin | ✅ |
| Security | `verify.shopify` route protection, HMAC webhook verification, iframe CSP | ✅ |
| Dashboard | Live parcel, delivery, return, sales, VAT, balance, and payment KPIs | ✅ |
| Orders | Shopify order list, COD/prepaid detection, pieces & weight calculation | 🟡 |
| Order sync | Select orders and push them to the GreenEx backend | ✅ |
| Shipments | Shipment list with tracking, COD, status, address, and delivery type | ✅ |
| Shipment actions | Details and edit screens for a shipment | 🟡 |
| Settings | GreenEx account authentication and merchant profile storage | ✅ |
| Preferences | Fulfilment location, fragile, insurance, account type, auto-push, price | ✅ |
| Webhooks | App uninstall, order, product, customer, and fulfilment events | 🟡 |
| Queue jobs | App install/uninstall and webhook job scaffolding | 🟡 |
| UI | Responsive Tailwind 4 layout, Flowbite, Font Awesome, green theme | ✅ |

**Legend:** ✅ implemented · 🟡 partially implemented / in progress

### 🔐 Shopify authentication & embedded admin

- OAuth install flow powered by [`kyon147/laravel-shopify`](https://github.com/Kyon147/laravel-shopify) `^25.1`.
- Embedded app experience via **Shopify App Bridge v3** and `shopify.app.toml`.
- Offline access tokens, configurable API scopes, and API version `2025-10`.
- `verify.shopify` middleware protects every embedded app route.
- Shop credentials are persisted on the `users` table (`shop_domain`, `shopify_domain`, `access_token`, `shopify_access_token`, `shopify_api_version`).
- `ShopAuthenticatedEvent` listener (`SaveShopifyCredentials`) creates or updates the shop record after authentication.
- `AllowIframe` middleware sets `frame-ancestors` so the app can render inside Shopify Admin.

### 📊 Dashboard

The dashboard requests live data from the GreenEx backend (`GET /dashboard`) and renders responsive KPI cards for:

- Total parcels, delivered parcels, returns, and in-transit shipments
- Total sales amount, delivery fees paid, VAT amount, and net profit
- Current balance, opening balance, payment processing, and paid amount
- Total shops, parcel-bank items, and payment requests

### 🛒 Orders

- Fetches Shopify orders through the Admin REST API (up to 100 per request).
- Displays order number, customer, email, phone, payment method, amount, pieces, weight, and payment type.
- Calculates total pieces and weight from Shopify line items.
- Detects **COD vs Prepaid** using the order's financial status.
- Supports multi-select and **“Send Selected Orders”** to the GreenEx `/order/save` endpoint with merchant, line-item, shipping-address, and note payloads.

### 🚚 Shipments

- Lists parcels from the GreenEx `/parcel/index` endpoint.
- Shows tracking ID, customer, phone, COD amount, weight, invoice, address, delivery type, and colour-coded status badges.
- Provides detail and edit routes for individual parcels.
- Controller methods are scaffolded for create, store, update, logs, filter, status updates, and deletion (routes currently commented out).

### ⚙️ Settings & merchant onboarding

- Authenticates the merchant against the GreenEx portal (`POST /signin`) with email, password, and API key.
- Stores the returned bearer token, merchant/hub IDs, wallet balance, and raw API response.
- Configurable preferences:
  - Fulfilment location (Islamabad, Lahore, Faisalabad, Rawalpindi, Karachi)
  - Fragile handling
  - Insurance
  - Account type (`live` / `offline`)
  - Automatic order push to the CMS
  - Price
- Masks the stored API token in the UI and supports AJAX updates without reloading the page.

### 🔔 Webhooks

| Shopify topic | Endpoint | Current behaviour |
| :--- | :--- | :--- |
| `app/uninstalled` | `POST /webhooks/app-uninstalled` | Removes the shop record |
| `orders/create` | `POST /webhooks/order-create` | Upserts an order payload |
| `orders/updated` | `POST /webhooks/order-update` | Updates an existing order payload |
| `products/update` | `POST /webhooks/product-update` | Upserts a product payload |
| `customers/create` | `POST /webhooks/customer-create` | Upserts a customer payload |
| `fulfillments/create` | `POST /webhooks/fulfillment-create` | Logs the fulfilment event |

Webhook requests are verified by the package's `AuthWebhook` middleware. During installation, `AppInstalledJob` also registers the required webhook subscriptions automatically.

> **Note:** the order/product/customer webhook handlers reference `App\Models\Order`, `Product`, and `Customer`. Those models and their migrations are part of the next milestone, so the corresponding webhooks are not yet fully persisted.

### 🧵 Background jobs

| Job | Responsibility |
| :--- | :--- |
| `AppInstalledJob` | Creates/updates the shop user and registers webhook subscriptions |
| `AppUninstalledJob` | Deletes or revokes the shop's stored credentials |
| `OrdersCreateJob` | Scaffold for order-created processing |
| `FulfillmentsCreateJob` | Scaffold for fulfilment-created processing |
| `FulfillmentsUpdateJob` | Scaffold for fulfilment-updated processing |
| `ShopUpdateJob` | Scaffold for shop-updated processing |

### 🎨 UI & experience

- Responsive layout built with **Tailwind CSS 4**, Flowbite, and Font Awesome.
- Green brand theme (`--color-green: #4a9400`) matching the GreenEx identity.
- Active-state navigation for Dashboard, Orders, Shipments, Settings, and Instructions.
- Mobile navigation and dropdown-ready profile menu.
- Shopify App Bridge title bar initialised from the `host` query parameter.

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Shopify["Shopify"]
        ADMIN["Shopify Admin<br/>(embedded iframe)"]
        STORE["Merchant Store"]
    end

    subgraph App["GreenEx Shopify App (Laravel 12)"]
        UI["Blade UI<br/>Tailwind 4 + App Bridge"]
        ROUTES["Routes + Middleware"]
        CTRL["Controllers"]
        JOBS["Queued Jobs"]
        DB[("Database<br/>users · shop_settings · shopify_stores")]
    end

    subgraph GreenEx["GreenEx Platform API"]
        API["REST API<br/>/signin · /dashboard · /parcel · /order"]
    end

    ADMIN --> UI
    UI --> ROUTES
    ROUTES --> CTRL
    STORE -- "OAuth + Admin API" --> CTRL
    STORE -- "Webhooks (HMAC)" --> ROUTES
    CTRL --> DB
    CTRL -- "Bearer token" --> API
    ROUTES --> JOBS
    JOBS --> DB
```

### Request flow

1. The merchant installs the app from Shopify Admin.
2. Shopify redirects through the OAuth callback; the package stores the shop and issues an offline token.
3. `SaveShopifyCredentials` upserts the shop record in `users`.
4. `AppInstalledJob` registers the required webhook subscriptions.
5. Embedded routes are protected by `verify.shopify` and rendered through App Bridge.
6. The merchant authenticates their GreenEx account on the Settings page.
7. The returned bearer token is stored in `shop_settings` and used for dashboard, order, and shipment API calls.
8. Shopify webhooks are verified and handled asynchronously through the queue.

### Data model

```mermaid
erDiagram
    USERS ||--o| SHOP_SETTINGS : "has one"
    USERS ||--o{ SHOPIFY_STORES : "owns"

    USERS {
        bigint id
        string name
        string email
        string shop_domain
        string shopify_domain
        string shopify_access_token
        string shopify_api_version
    }

    SHOP_SETTINGS {
        bigint id
        bigint user_id
        string shop_domain
        string email
        string api_token
        string fulfillment_location
        boolean fragile
        boolean insurance
        enum account_type
        boolean auto_push_cms
        decimal price
    }

    SHOPIFY_STORES {
        bigint id
        bigint user_id
        string shop_domain
        string access_token
        string api_version
    }
```

---

## 🛠 Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | PHP 8.2+, Laravel 12 |
| Shopify integration | `kyon147/laravel-shopify` 25.1, Shopify Admin API `2025-10`, App Bridge v3 |
| Frontend | Blade, Tailwind CSS 4, Flowbite, Font Awesome, jQuery, Vite 7 |
| Database | SQLite by default; MySQL/MariaDB supported |
| Queue / Cache / Session | Database drivers by default; Redis-ready configuration |
| HTTP client | Guzzle 7 |
| Tooling | Composer, npm, Laravel Pint, PHPUnit 11, Laravel Pail, Laravel Sail, IDE Helper |

---

## 🚀 Getting Started

### Prerequisites

- PHP **8.2+** with `openssl`, `pdo`, `mbstring`, `curl`, `fileinfo`
- Composer 2
- Node.js 18+ and npm
- SQLite (default) or MySQL/MariaDB
- A [Shopify Partner](https://partners.shopify.com/) account and a development store
- [Shopify CLI](https://shopify.dev/docs/apps/tools/cli) 3.x
- Laragon, XAMPP, Valet, or Laravel Sail for local hosting
- A public HTTPS tunnel for OAuth and webhooks (Shopify CLI can provide one)

### 1. Clone the repository

```bash
git clone https://github.com/zakeerio/greenex-shopify-app.git
cd greenex-shopify-app
```

### 2. Install dependencies

```bash
composer install
npm install
```

### 3. Configure the environment

```bash
cp .env.example .env
php artisan key:generate
```

Add the Shopify and GreenEx settings to `.env`:

```dotenv
APP_NAME=GreenEx
APP_ENV=local
APP_DEBUG=true
APP_URL=https://greenex-shopify-app.test

# Database — SQLite by default
DB_CONNECTION=sqlite

# Or MySQL
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=greenex_shopify
# DB_USERNAME=root
# DB_PASSWORD=

# Shopify
SHOPIFY_API_KEY=your-shopify-api-key
SHOPIFY_API_SECRET=your-shopify-api-secret
SHOPIFY_APP_NAME="GreenEx-dev"
SHOPIFY_API_VERSION=2025-10
SHOPIFY_API_GRANT_MODE=OFFLINE
SHOPIFY_FRONTEND_TYPE=MPA
SHOPIFY_API_SCOPES="read_all_orders,read_assigned_fulfillment_orders,write_assigned_fulfillment_orders,read_fulfillments,write_fulfillments,read_merchant_managed_fulfillment_orders,write_merchant_managed_fulfillment_orders,read_orders,write_orders"

# GreenEx backend
BACKEND_API_URL=https://your-greenex-api.example.com
BACKEND_API_API=your-greenex-api-key

# Queue, cache, session
QUEUE_CONNECTION=database
CACHE_STORE=database
SESSION_DRIVER=database
```

> `BACKEND_API_API` is the legacy environment key used by the codebase for the GreenEx API key. Keep the name as-is unless you update the controllers and config together.

### 4. Prepare the database

```bash
php artisan migrate
```

The default SQLite setup creates `database/database.sqlite` automatically. For MySQL, create the database first and update the credentials above.

### 5. Build frontend assets

```bash
npm run build
```

For local development:

```bash
npm run dev
```

### 6. Run the application

```bash
php artisan serve
php artisan queue:work
```

Or start the full development stack in one command:

```bash
composer dev
```

This runs the Laravel server, queue listener, log viewer (Pail), and Vite together.

### 7. Connect the Shopify app

```bash
shopify app config link
shopify app dev
```

Make sure the URLs in `shopify.app.toml` match your local or tunneled domain:

```toml
application_url = "https://greenex-shopify-app.test/"
embedded = true

[auth]
redirect_urls = ["https://greenex-shopify-app.test/authenticate"]
```

On install, the app registers its webhook subscriptions. If you use a tunnel or change domains, update the webhook addresses in the Shopify Partner Dashboard or reinstall the app.

### 8. Open the app

1. Open your development store's admin.
2. Go to **Apps → GreenEx-dev**.
3. Approve the requested scopes.
4. Open **Settings** and authenticate your GreenEx merchant account.
5. Explore the dashboard, orders, and shipments.

---

## 🗺 Routes

### Embedded app routes

All routes below are protected by the `verify.shopify` middleware.

| Method | URI | Controller action | Name | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/` | `ShopifyController@dashboard` | `home` | App home / dashboard |
| `GET` | `/dashboard` | `ShopifyController@dashboard` | `dashboard` | KPI dashboard |
| `GET` | `/orders` | `ShopifyController@fetchOrders` | `orders` | Shopify order list |
| `GET` | `/settings` | `ShopSettingsController@index` | `settings` | Merchant settings |
| `POST` | `/settings/authenticate` | `ShopSettingsController@authenticateAndSave` | `authenticateAndSave` | GreenEx sign-in & save |
| `POST` | `/settings/save` | `ShopSettingsController@store` | `savesettings` | Save full settings payload |
| `POST` | `/settings/update` | `ShopSettingsController@updatesetting` | `updatesetting` | Update preferences via AJAX |
| `GET` | `/shipments` | `ShipmentController@index` | `shipments` | Shipment list |
| `GET` | `/parcel/details/{id}` | `ShipmentController@details` | `parcel.details` | Shipment details |
| `GET` | `/parcel/edit/{id}` | `ShipmentController@edit` | `parcel.edit` | Edit shipment |

### Webhook routes

| Method | URI | Handler |
| :--- | :--- | :--- |
| `POST` | `/webhooks/app-uninstalled` | `ShopifyWebhookController@appUninstalled` |
| `POST` | `/webhooks/order-create` | `ShopifyWebhookController@orderCreate` |
| `POST` | `/webhooks/order-update` | `ShopifyWebhookController@orderUpdate` |
| `POST` | `/webhooks/product-update` | `ShopifyWebhookController@productUpdate` |
| `POST` | `/webhooks/customer-create` | `ShopifyWebhookController@customerCreate` |
| `POST` | `/webhooks/fulfillment-create` | `ShopifyWebhookController@fulfillmentCreate` |

### Scaffolded routes

The following shipment actions exist in `ShipmentController` but are currently commented out in `routes/web.php`:

`parcel.create`, `parcel.store`, `parcel.update`, `parcel.logs`, `parcel.filter`, `parcel.updateStatus`, `parcel.delete`.

---

## 📁 Project Structure

```text
greenex-shopify-app/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── ShopifyController.php          # Dashboard + Shopify orders
│   │   │   ├── ShopSettingsController.php     # GreenEx sign-in & preferences
│   │   │   ├── ShipmentController.php         # Shipment list/details/edit
│   │   │   ├── ShopifyWebhookController.php   # Webhook handlers
│   │   │   ├── ShopifyAuthController.php      # OAuth callback
│   │   │   └── WebhookController.php          # Verified webhook example
│   │   └── Middleware/
│   │       ├── AllowIframe.php                # CSP frame-ancestors
│   │       └── VerifyShopifyEmbedded.php      # JWT / HMAC verification
│   ├── Jobs/                                  # Install, uninstall, webhook jobs
│   ├── Listeners/
│   │   └── SaveShopifyCredentials.php         # Persist authenticated shop
│   ├── Models/
│   │   ├── User.php                           # Shopify shop model
│   │   ├── ShopSetting.php                    # GreenEx merchant settings
│   │   └── ShopifyStore.php                   # Store token record
│   └── Providers/
├── bootstrap/app.php                          # Middleware aliases & routing
├── config/
│   ├── app.php                                # GreenEx backend config
│   └── shopify-app.php                        # Shopify package config
├── database/migrations/                       # Users, shops, settings, queue tables
├── resources/views/
│   ├── layouts/                               # App shell, navbar, scripts
│   ├── partials/card.blade.php                # KPI card component
│   ├── dashboard.blade.php
│   ├── orders.blade.php
│   ├── shipments.blade.php
│   └── settings.blade.php
├── routes/web.php                             # App + webhook routes
├── shopify.app.toml                           # Shopify CLI app configuration
├── composer.json
├── package.json
└── vite.config.js
```

---

## 🔒 Security Notes

- Shopify webhooks are authenticated with HMAC signatures through the package middleware.
- Embedded routes use Shopify session-token verification (`verify.shopify`).
- Access tokens and GreenEx bearer tokens are stored server-side and never exposed directly in the UI (the API key is masked in Settings).
- Never commit `.env`, tokens, or merchant credentials.

### Before production

This project is under active development. Remove the following development shortcuts before going live:

- [ ] Re-enable CSRF protection in `bootstrap/app.php` (currently excluded globally).
- [ ] Remove the hard-coded bearer token from `resources/views/layouts/scripts.blade.php` and read it from the environment.
- [ ] Enable TLS verification for Guzzle calls (currently `'verify' => false` for local SSL).
- [ ] Remove `dd()` / debug output from `ShopifyController` and `VerifyShopifyEmbedded`.
- [ ] Add rate limiting and request validation to webhook and settings endpoints.
- [ ] Rotate any credentials that were committed during development.

---

## 🧭 Roadmap

- [x] Embedded Shopify app with App Bridge
- [x] OAuth installation and shop persistence
- [x] HMAC-verified webhook endpoints
- [x] GreenEx merchant authentication and settings
- [x] Dashboard KPIs
- [x] Order listing and order push to GreenEx
- [x] Shipment listing, details, and edit routes
- [ ] Add `Order`, `Product`, and `Customer` models + migrations for webhook persistence
- [ ] Enable shipment create, update, logs, filter, status, and delete routes
- [ ] Add the missing `shipments.details` and `shipments.edit` Blade views
- [ ] Replace remaining job stubs with production handlers
- [ ] Add feature tests for auth, settings, webhooks, and order sync
- [ ] Add Shopify billing / plan support
- [ ] Add observability: structured logs, failed-job alerts, and health checks

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "feat: add your feature"`.
4. Push the branch: `git push origin feature/your-feature`.
5. Open a pull request.

Please keep the existing Laravel, Blade, and Tailwind conventions, and run the test suite before opening a PR:

```bash
php artisan test
./vendor/bin/pint
```

---

## 👨‍💻 Author

<div align="center">

<a href="https://github.com/zakeerio/zakeerio">
  <img src="https://github.com/zakeerio.png" width="96" alt="Zahid Ali Keerio" />
</a>

### Zahid Ali Keerio

**Senior Laravel & PHP Backend Engineer · SaaS & eCommerce Developer**

[![GitHub](https://img.shields.io/badge/GitHub-zakeerio-181717?style=flat-square&logo=github)](https://github.com/zakeerio)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zakeerio/)
[![Portfolio](https://img.shields.io/badge/Portfolio-DevNuro-00B8D9?style=flat-square&logo=google-chrome&logoColor=white)](https://devnuro.pixeltechnosol.com/)
[![Agency](https://img.shields.io/badge/Agency-Pixel_TechnoSol-2563EB?style=flat-square&logo=google-chrome&logoColor=white)](https://pixeltechnosol.com/)

</div>

| | |
| :--- | :--- |
| **Name** | Zahid Ali Keerio |
| **Role** | Senior Laravel Developer · Senior PHP Backend Engineer |
| **Experience** | 10+ years in backend engineering, SaaS, APIs, and eCommerce |
| **Location** | Pakistan · Available for remote & international opportunities |
| **Specialties** | Laravel, PHP 8+, MySQL, MongoDB, Redis, REST APIs, Shopify, WooCommerce |
| **GitHub profile** | [github.com/zakeerio/zakeerio](https://github.com/zakeerio/zakeerio) |
| **GitHub** | [github.com/zakeerio](https://github.com/zakeerio) |
| **LinkedIn** | [linkedin.com/in/zakeerio](https://www.linkedin.com/in/zakeerio/) |
| **Portfolio** | [devnuro.pixeltechnosol.com](https://devnuro.pixeltechnosol.com/) |
| **Agency** | [pixeltechnosol.com](https://pixeltechnosol.com/) |

> I build scalable SaaS applications, REST APIs, backend systems, Shopify integrations, and eCommerce solutions. If you need help with a Laravel backend, a Shopify app, or an API integration, let's connect.

---

## 🙏 Acknowledgements

- [Laravel](https://laravel.com)
- [Shopify](https://shopify.dev)
- [kyon147/laravel-shopify](https://github.com/Kyon147/laravel-shopify)
- [Tailwind CSS](https://tailwindcss.com)
- [Flowbite](https://flowbite.com)

---

## 📄 License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

<div align="center">

**Built with ❤️ by [Zahid Ali Keerio](https://github.com/zakeerio/zakeerio)**

⭐ If this project helps you, consider giving it a star.

</div>
