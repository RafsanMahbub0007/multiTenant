# Multi Tenant System

A **multi-tenant Laravel 12 application** for managing buildings, flats, tenants, and bills.  
Supports **Super Admins**, **House Owners** with role-based access control using [Spatie Laravel Permission](https://spatie.be/docs/laravel-permission).


--- 
### Online Over View : Go to the link bellow
https://developer.nexthubz.com/

and use these User credentials to Login So view The Dashboard Panel

### User Credentials
| Role        | Login Email         | Password   | Abilities    |
|-------------|---------------------| ---------- | ------------ |
| Admin       | admin@example.com   | password   | Manage everything |
| Owner       | test@test.com       | password   | Manage flats, bills, categories |

---

### Super Admin
- Manage **House Owners**.
- Create and assign **Tenants** to buildings.
- View or remove tenants.

### House Owner
- Manage **Flats** in their buildings.
- Define **Bill Categories** (Electricity, Gas, Water, Utility).
- Create **Bills** for flats and manage dues.
- Receive **email notifications** when bills are created or paid.

### Tenant
- Receive notifications about **new bills** and **successful payments**.

---

## Tech Stack
- **Backend**: Laravel 12 (PHP 8.3)
- **Frontend**: Blade + Bootstrap
- **Database**: MySQL
- **Auth & Roles**: [Spatie Roles & Permissions](https://github.com/spatie/laravel-permission)
- **Notifications**: Laravel Mailable + Queue

---


---
## Local Setup Instructions
```bash
git clone https://github.com/RafsanMahbub0007/multiTenant.git

cd multiTenant

composer install

cp .env.example .env

php artisan key:generate

```

```env
APP_NAME="MultiTenant"
APP_ENV=local
APP_KEY=
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=multitenant
DB_USERNAME=root
DB_PASSWORD=

MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=admin@example.com
MAIL_FROM_NAME="${APP_NAME}"
```
```bash
npm install && npm run dev

php artisan migrate --seed

php artisan serve

php artisan queue:work
```

---
### Email Notifications 
- **Bill Created** → Notifies House Owner

- **Bill Paid** → Notifies House Owner + Admin

- Ensure MAIL settings are configured in (`.env`).



### Sample Data

Sample includes:

- 1 Admin

- 2 House Owners

- Multiple Flats

- Predefined Bill Categories

- Assigned Tenants & Bills

--- 
### User Credentials
| Role        | Login Email  | Password   | Abilities    |
|-------------|--------------| ---------- | ------------ |
| Admin       | `admin@example.com` | `password` | Manage everything |
| House Owner | `test@test.com` | `password` | Manage flats, bills, categories |



