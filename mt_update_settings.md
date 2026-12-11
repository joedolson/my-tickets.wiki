## Auto-generated Example

```php
add_filter(
   'mt_update_settings',
    function(
        string $settings,
        $post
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
- `$post`

## Files

- [src/mt-settings.php:116](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L116)
```php
apply_filters( 'mt_update_settings', $settings, $post )
```

- [src/mt-settings.php:119](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L119)
```php
apply_filters( 'mt_update_settings', '', $post )
```



[← All Hooks](Hooks)
