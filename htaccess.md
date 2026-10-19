# Pair framework: htaccess

Pair's starter project uses a root `.htaccess` to forward requests internally to `public/`, then `public/.htaccess` to route application URLs to `index.php`. These are internal rewrites, not browser redirects.

The examples below follow that two-level layout and use Apache 2.4 authorization syntax. Compare them with the starter project's [root rules](https://github.com/viames/pair_boilerplate/blob/main/.htaccess) and [public rules](https://github.com/viames/pair_boilerplate/blob/main/public/.htaccess) when adopting them in an existing application. Preserve application-specific routes and public assets.

## Root `.htaccess`

Forwarding to `public/` alone does not protect private files. Deny dotfiles, project metadata, and private directories explicitly:

```apacheconf
Options -Indexes -MultiViews

<FilesMatch "^\.|^(composer\.(json|lock|phar)|migrate-cli\.php|migrate\.php|README\.md|cronjob\.php|routes\.php|rsync-exclude\.txt)$">
  Require all denied
</FilesMatch>

RewriteEngine On
RewriteRule ^(classes|migrations|translations|vendor|widgets|tests)/ - [R=404,L]
RewriteRule ^public/ - [L]
RewriteRule ^(.*)$ public/$1 [L]
```

The `^public/` guard prevents repeated forwarding when Apache processes the rewritten request. Add application-owned private directories to the deny rule when necessary.

## `public/.htaccess`

```apacheconf
Options +FollowSymLinks -Indexes -MultiViews
RewriteEngine On

# Deny dotfiles and executable/configuration files except the front controller.
<FilesMatch "^\.|^manifest\.xml$|\.(php|ini)$">
  Require all denied
</FilesMatch>
<Files "index.php">
  Require all granted
</Files>

# Serve existing public files and directories directly.
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]

# Return 404 for missing assets instead of rendering an application page.
RewriteCond %{REQUEST_FILENAME} \.(css|js|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot|otf|webp|mp4|webm|ogg|mp3|wav|json|xml|map)$ [NC]
RewriteRule ^ - [R=404,L]

# Route application requests through Pair.
RewriteRule ^ index.php [L]
```

Applications with dynamic routes ending in one of those asset extensions must add their exception before the missing-asset rule. Existing files with denied names remain protected by the authorization rules.

Older starter configurations may use `Order`, `Allow`, and `Deny`. Apache 2.4 provides these only through the compatibility module; use `Require` for new configurations and avoid mixing the two authorization styles. See the [Apache 2.4 upgrade guide](https://httpd.apache.org/docs/2.4/upgrading.html).

## Server requirements and troubleshooting

* Enable `mod_rewrite` and permit the relevant directives through `AllowOverride` or `AllowOverrideList`. With `AllowOverride None`, Apache ignores `.htaccess` files.
* If `Options` is forbidden by the hosting configuration, set the required options in the virtual host or ask the host to provide them. A forbidden directive can produce HTTP 500; inspect the Apache error log before changing rules.
* Keep `FollowSymLinks` or the server's permitted equivalent aligned with its rewrite policy; do not disable it blindly when diagnosing a routing error.
* Keep the document root, internal rewrite layout, and Pair's request-derived `URL_PATH` / `BASE_HREF` consistent, particularly when hosting under a subdirectory.
* Nginx does not read `.htaccess`; configure equivalent routing and private-file restrictions in its server configuration.

Apache recommends putting rules in the main server configuration when you control it. See the official [`.htaccess` tutorial](https://httpd.apache.org/docs/2.4/howto/htaccess.html) for directive permissions and troubleshooting.

## Manual verification

After applying rules to a test application:

1. Open a normal application route and verify it reaches the front controller without exposing `/public/` in the browser URL.
2. Load an existing public CSS or JavaScript file and confirm it is served directly.
3. Request a missing asset and confirm HTTP 404 rather than an HTML application page.
4. Confirm `/.env`, `/composer.json`, `/vendor/`, `/classes/`, and direct PHP files other than the front controller cannot be downloaded.
5. Repeat the checks with the application's URL prefix if it runs in a subdirectory.

See also: [index.php](index), [Application](Application), [Configuration file](Configuration-file).
