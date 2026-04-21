# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Rent_cars** is a Symfony 5.1 car rental web application (Audi vehicles). The entire UI, validation messages, and code comments are written in **French**. It uses PHP 7.3+, Doctrine ORM, Twig templates, Bootstrap 4, and Webpack Encore for asset bundling.

## Common Commands

### Setup
```bash
composer install
npm install
```

### Database
```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
php bin/console doctrine:fixtures:load   # optional: seed fake data
```

### Development Server
```bash
symfony server:start -d
# or
php -S localhost:8000 -t public
```

### Assets (Webpack Encore)
```bash
npm run dev          # one-time dev build
npm run watch        # watch mode
npm run build        # production build
```

### Symfony CLI shortcuts
```bash
php bin/console cache:clear
php bin/console make:entity       # generate entity
php bin/console make:migration    # generate migration from entity changes
php bin/console doctrine:migrations:migrate
```

### Tests
```bash
php bin/phpunit                          # run all tests
php bin/phpunit tests/path/to/Test.php  # run a single test file
```
> Note: `tests/` currently only contains the bootstrap file — no test classes exist yet.

## Architecture

### Request Lifecycle
Routes → Controller → Service/Repository → Entity → Twig Template

Symfony's autowiring handles all dependency injection. Controllers are thin; business logic (availability checks, amount calculation) lives in the Entity or Service layer.

### Entities & Key Business Logic

**`src/Entity/`** — 5 Doctrine ORM entities using annotation-based mapping:

- **`Car`** — Has `getNotAvailableDays()`: aggregates all booked date ranges into a flat array of `DateTime` objects used to block dates in the booking form.
- **`Booking`** — Contains the core booking logic:
  - `@ORM\PrePersist` callback `prepersist()` auto-sets `createdAt` and calculates `amount = car.price × days`.
  - `isbookableDates()` validates no overlap with existing bookings.
  - `getDaysBooking()` expands a date range into individual days for comparison.
- **`User`** — Implements `UserInterface`; `@ORM\PrePersist`/`PreUpdate` callback auto-generates a slug from `firstName + lastName`.
- **`Category`** — Simple lookup table; implements `__toString()` for form rendering.
- **`PasswordUpdate`** — DTO (not persisted) used only for the change-password form flow.

### Forms

**`src/Form/ApplicationType`** is the base class for all form types. It provides `getConfiguration($label, $placeholder, $options = [])` — call this in `buildForm()` to produce a consistently styled options array instead of building one manually.

**`BookingType`** uses a custom `DataTransformer` to convert French-format dates (`d/m/Y`) to `DateTime` objects.

### Authorization

Two custom Symfony Voters in `src/Security/Voter/`:
- **`AccountVoter`** — Attribute `CAN_EDIT_PROFILE`: only the profile owner can edit their own account.
- **`CarVoter`** — Controls car edit/delete operations.

Controllers call `$this->denyAccessUnlessGranted('CAN_EDIT_PROFILE', $user)` rather than relying on `access_control` in `security.yaml`.

### Search & Pagination

**`src/Data/SearchCarData`** is a DTO that carries filter state (title keyword, categories array, min/max price, current page).

**`src/Repository/CarRepository`** builds DQL queries dynamically from a `SearchCarData` instance:
- `findSearch(SearchCarData)` — returns a `KnpPaginator` result (6 items/page).
- `findMinMax(SearchCarData)` — returns `[min, max]` price for the slider UI, ignoring price filters.
- Both share `getSearchQuery()` (private) to avoid duplication.

**`src/Service/Pagination`** — A generic custom pagination service (separate from KnpPaginator); currently used for simpler list pages.

### Frontend Assets

Webpack Encore entry points in `assets/js/`:
- `slider.js` — NouiSlider price-range filter (updates hidden min/max inputs and submits the search form).
- `datepicker.js` — js-datepicker for booking start/end dates; disabled dates come from `Car.getNotAvailableDays()` rendered into the page as JSON.
- `login.js`, `register.js` — Minor UI interactions.

SCSS lives in `assets/styles/`; compiled output goes to `public/build/`.

### File Uploads

Car cover images are uploaded to `public/uploads/` (configured in `config/services.yaml` as the `%upload_directory%` parameter). Images are served directly from the web root.

### Environment

- Database: MySQL/MariaDB — configured via `DATABASE_URL` in `.env`.
- Password hashing: `bcrypt` (configured in `security.yaml`).
- Authentication: Form login via `account_login` route; logout redirects to `cars_home`.
