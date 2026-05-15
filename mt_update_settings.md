## Auto-generated Example

```php
add_filter(
   'mt_update_settings',
    function(
        string $settings,
        $_POST
    ) {
        // Your code here.
        return $settings;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$settings` Other variable names: `$value`
- `$_POST` Other variable names: `$post`

## Files

- [src/mt-settings.php:115](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L115)
```php
apply_filters( 'mt_update_settings', $settings, $_POST )
```

- [src/mt-settings.php:118](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L118)
```php
apply_filters( 'mt_update_settings', '', $post )
```



[← All Hooks](Hooks)
