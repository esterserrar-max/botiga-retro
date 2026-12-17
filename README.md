# Botiga retro (Drupal 11.3.5)

A retro and second-hand e-commerce project built with **Drupal 11.3.5** as part of an academic assignment (PAC 2) by **Ester Serra Rodriguez**. The project was developed locally using **MAMP** and tested on a university server environment (UOC).

> **Note on documentation:** Detailed development and testing documents are available in the `docs/` folder in Catalan (`DESENVOLUPAMENT DE LA PAC 2_EsterSerra.pdf` and `DOCUMENTACIÓ DE PROVES_EsterSerra.pdf`).

---

## Key Features Implemented

* **Custom Content Type & Taxonomy:** Created a product content type (`Producte-retro-vintage` / `Productes retro-vintage`) with fields for price, weight, condition, era, dimensions, second-hand status, and product image with alt text. Linked a `Categoria` vocabulary using an entity reference field.
* **Product Catalog & Filtering:** Built a `Catàleg` view displaying products with exposed filters for price range (`between`), second-hand grouping (`Nou` / `Segona mà`), and category (`is one of`).
* **Similar Products Block:** Configured a `Productes Similars` view block using contextual filters (`Has Taxonomy Term ID` and content `ID` excluded from the current node) and placed it on product pages via **Layout Builder** and **Layout Discovery**.
* **Vendor Role & Permissions:** Created a `Venedor` role with permissions to create and edit their own content, view their own unpublished content (configured with the default `Published` option unchecked for review), and use the administration toolbar.
* **Navigation, Informational Views & Footer:** Created views and navigation links for *Inici*, *Catàleg*, *Els meus productes* (filtered by logged-in user ID and restricted to authenticated/vendor/administrator roles), *Venedors* (filtered by the `Venedor` role), *Sobre Nosaltres*, *Preguntes Freqüents*, and *API*. Added a custom block (`Credits footer`) displaying the author's name in `Footer Top`.
* **Featured Items on Front Page:** Configured the front page view with manual featured selection, random sorting (`Global: Random`), and a pager set to 5 items.

---

## Environment & Troubleshooting Notes

* **Local Setup & Styling:** Initial database connection errors occurred before creating the database, and an unstyled page after installation was resolved by clearing cache and adjusting CSS/JS aggregation settings. Image sizing and label visibility (`Hidden` label on `Imatge`) were refined through display settings and custom CSS.
* **REST API View (`Api Products`):** Enabled `RESTful Web Services` and `Serialization` modules and configured a `Productes retro-vintage` view with a JSON REST export. While the Views preview returned JSON data, accessing the public API URL directly failed due to server/environment limitations and test URL configurations.
* **External Server Deployment (UOC):** Migrated the site and database SQL dump to the university server and resolved environment issues including relative `autoload.php` paths (`__DIR__`), a symbolic link for `vendor`, database credentials and driver namespace configuration in `settings.php`, recursive `755` permissions on `sites/default/files` (`$settings['file_public_path']`), manual cache clearing, and navigating via `index.php` where `.htaccess` directives triggered `500`/`404` responses.

---

## Repository Contents

* **Drupal project files:** `composer.json`, `composer.lock`, `web/`, and `recipes/` (excluding `vendor/`, `sites/*/files/`, `sites/*/settings.php`, local binary MySQL data, and `.DS_Store` via `.gitignore`).
* **Database dump:** `database/EsterSerra_db.sql`.
* **Documentation (Catalan):** `docs/DESENVOLUPAMENT DE LA PAC 2_EsterSerra.pdf` and `docs/DOCUMENTACIÓ DE PROVES_EsterSerra.pdf`.
