# Gadget Guru API

REST API backend for Gadget Guru, an app that helps electronics students and hobbyists identify integrated circuits: search by part number, read the chip's datasheet details, and find nearby shops that stock it.

This is the backend of my graduation project for the B.Sc. in Electronics and Communication Engineering at Mansoura University (2025). The client app is not part of this repository; what is here is the API and the admin panel.

## Stack

- PHP 8.2, Laravel 11
- Laravel Sanctum for API tokens
- Filament v4 for the admin panel
- Laravel Socialite (Google, Facebook, GitHub)
- MySQL 8 (the repository also ships a DDEV config, which runs MariaDB 10.11 behind nginx)
- Vite and Tailwind CSS

## Features

### Accounts

- Login, registration with email verification, and logout
- OTP flow for forgotten passwords (`POST /api/forget-password`, then `POST /api/verify-otp`)
- Social login through Google, Facebook or GitHub
- Protected routes run behind `auth:sanctum`

### IC catalog

- Search by name, common name or slug
- Search by a part code pulled out of a longer text (for example text read off a photo of the chip), and a regex match against stored names
- Image upload: the photo goes to a separate Python OCR service ([python-ocr](https://github.com/MGhait/python-ocr), a Flask app using EasyOCR) that returns the text it reads, including the part code; the API then matches that code against the catalog
- Popular ICs, a view counter and likes
- Saved ICs per user (many-to-many through `ic_user`)
- Per IC details: description, chip image, logic diagram, features, packages, electrical parameters, truth table and a video URL

### Stores

- Nearby stores by latitude, longitude and radius, using a haversine distance in SQL
- Stores that stock a given IC
- Inventory rows per store and IC

### Other

- File and image upload endpoints
- Contact message endpoint
- App settings endpoint (about, why us, goal, vision, footer)
- Static policy and data deletion pages

## Data model

- `IC`: name, common name, slug, manufacturer, view count, likes, video URL, main image, logic diagram
- `ICDetails`: description per IC, plus chip image and logic diagram references
- `Feature`: one feature per row, per IC details
- `Package`: package name, number and size
- `Parameter`: technology family, min and max voltage, channels, inputs per channel, min and max temperature
- `TruthTable`: input and output rows per IC
- `Store`: name and coordinates; `ICStore` is the inventory row and the pivot between IC and Store
- `Image`, `File`: uploaded media
- `User`: saved ICs, location, phone, OTP fields, social provider
- `Admin`: Filament panel user
- `Message`: contact form; `Setting`: app-wide text blocks

## Main endpoints

Auth

- `POST /api/login`, `POST /api/register`, `GET /api/verify`, `POST /api/sendEmail`, `POST /api/reset-password`, `POST /api/logout`
- `POST /api/forget-password`, `POST /api/verify-otp`
- `GET /api/{provider}/login`, `GET /api/{provider}/redirect`

Catalog

- `GET /api/ic`, `GET /api/ic/popular`, `GET /api/ic/show`
- `POST /api/ic/search`, `POST /api/ic/searchic`, `POST /api/ic/searchforic`
- `POST /api/ic/store`, `POST /api/ic/imagestore`, `POST /api/ic/description`, `POST /api/ic/truthTable`
- `POST /api/ic/save`, `GET /api/ic/saved`, `POST /api/ic/remove`
- `POST /api/ic/details/store-details`, `POST /api/ic/details/store-parameters`, `POST /api/ic/details/store-packages`, `POST /api/ic/details/store-features`, `GET /api/ic/details`

Stores

- `GET /api/stores`, `POST /api/stores/nearby`, `POST /api/stores/nearat/{distance}`, `POST /api/stores/find/{ic}`

Other

- `POST /api/file/upload`, `POST /api/message`, `GET /api/settings`, `GET /api/profile`, `POST /api/profile`

## Admin panel

Filament panel at `/admin`, with resources for ICs (features, packages and parameters as relation managers) and stores (inventory and ICs as relation managers), widgets for totals, top viewed ICs and ICs per store, and a map page for user locations.

## Running it locally

Requires PHP 8.2, Composer, Node and a MySQL database.

```bash
composer install
cp .env.example .env
php artisan key:generate
npm install
npm run build
php artisan migrate --seed
php artisan serve
```

Then point Laravel at your database in `.env`:

```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

The API is then at `http://127.0.0.1:8000/api` and the admin panel at `/admin`. If you prefer containers, the repository also ships a DDEV config in `.ddev`.

## Known limitations

- `POST /api/imageUpload` depends on the separate [python-ocr](https://github.com/MGhait/python-ocr) service, and the Laravel controller that calls it is not committed in this repository, so that route does not run from this repo alone.

## Future work

- Feature tests for the API: auth, IC search and the store endpoints are untested, and the suite is still Laravel's defaults.
- Return a clear error when the OCR service is unavailable instead of a generic failure.
