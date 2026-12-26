# Wick Bank template

A Laravel 8 dashboard template with public pages, customer account views and an administration area. It uses Blade and Livewire for the interface and Laravel Mix for frontend assets.

## Find the code behind a page

Start with [routes/web.php](routes/web.php). It loads separate route files for the public site, customers, administrators and chatbot.

| Area | Routes | Views |
| --- | --- | --- |
| Public site | [home.php](routes/home.php) | [Home templates](resources/views/home/) |
| Customers | [user.php](routes/user.php) | [User dashboard](resources/views/user/) |
| Administration | [admin.php](routes/admin.php) | [Admin dashboard](resources/views/admin/) |

[Shared layouts](resources/views/layouts/) and [Livewire views](resources/views/livewire/) are useful places to check when a change affects more than one page.

## Local review

The repository uses a root-level [index.php](index.php). Keep configuration, database exports, logs and archives outside any web-accessible directory. Use an isolated environment, a disposable database and fictional accounts. Leave external payment and messaging integrations disconnected.

- Check PHP and extension requirements in [composer.json](composer.json). The dependency versions are pinned in `composer.lock`.
- Review the [database migrations](database/migrations/) against the screens you want to test. Use a clean schema and synthetic fixtures.
- Check [webpack.mix.js](webpack.mix.js) for asset paths and [package.json](package.json) for build scripts.

## Frontend assets

With Node.js and npm installed, run `npm ci` followed by `npm run dev` for a development build. Use `npm run watch` while editing or `npm run prod` for an optimized bundle. These commands compile assets only.
