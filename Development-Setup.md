To enable debugging mode in Wordpress, open wp-config.php from the wordpress root directory. Search for `WP_DEBUG` and set it to `true`. 

```php
define('WP_DEBUG_LOG', true);
```

See [http://codex.wordpress.org/Debugging_in_WordPress](http://codex.wordpress.org/Debugging_in_WordPress).