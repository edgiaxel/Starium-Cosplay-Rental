# Costume Rental Web

Archived coursework source for a costume rental website. The repository description identifies it as a PBWL final project. The project and any live deployment were not run or independently verified during this archive cleanup.

## What the source contains

The Laravel source includes a costume catalog, public renter store pages, account and profile routes, costume listing management, orders, favorites, reviews, and administrator screens for users, stores, listings, banners, discounts, and moderation. These features are present in the source tree. This README does not claim that the flows have passed runtime checks.

## Technology

- PHP 8.2 or newer, as specified in `composer.json`
- Laravel 12
- Blade templates
- Vite and Tailwind CSS
- Laravel migrations, seeders, and PHPUnit feature tests

## Local inspection setup

Use a disposable local database. The old SQL export is no longer in the current source tree because it included inserted account and customer-related rows. The migrations define the schema. Review the seeders before loading data.

```sh
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
npm ci
npm run build
composer test
```

These commands are documented setup candidates, not verified results. PHP, Composer, and the project dependencies were unavailable during archive cleanup, so no install, migration, test, or build ran.

For local development, `composer run dev` starts the Laravel server, queue listener, log viewer, and Vite process. Inspect that script before using it in an environment with existing services.

## Archive notes

This is a preserved coursework project, not an actively maintained rental service. The SQL export and generated `project_file.txt` snapshot were removed from the current tree. Older Git commits still contain the export. No history rewrite has been performed.

The login demo-account autofill was removed as a safety fix. Treat this as a draft UI cleanup; no broader visual redesign was made. See `DESIGN.md` for the direction drawn from the existing interface.

No project license is declared. Confirm ownership and third-party asset rights before reuse or redistribution.
