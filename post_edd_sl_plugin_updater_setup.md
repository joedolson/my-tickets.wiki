
Fires after the $edd_plugin_data is setup.

## Auto-generated Example

```php
add_action(
   'post_edd_sl_plugin_updater_setup',
    function( array $edd_plugin_data ) {
        // Your code here.
    }
);
```

## Parameters

- *`array`* `$edd_plugin_data` Array of EDD SL plugin data.

## Files

- [src/updates/EDD_SL_Plugin_Updater.php:69](https://github.com/joedolson/my-tickets/blob/master/src/updates/EDD_SL_Plugin_Updater.php#L69)
```php
do_action( 'post_edd_sl_plugin_updater_setup', $edd_plugin_data )
```



[← All Hooks](Hooks)
