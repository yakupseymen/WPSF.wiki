## Including the library in your plugin or theme

1. Place the wpsf directory inside of your theme or plugin.
2. Paste the below code inside your theme functions.php file.

for plugin `/wp-content/plugins/plugin-name/lib/wpsf` or anywhere.
```php
require_once plugin_dir_path( __FILE__ ) .'/lib/wpsf/wpsf.php';
```
for theme `/wp-content/themes/theme-name/lib/wpsf` or anywhere.
```php
require_once get_theme_file_path( __FILE__ ) .'/lib/wpsf/wpsf.php';
```