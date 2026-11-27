
Filter settings array before saving option.

## Auto-generated Example

```php
add_filter(
   'mt_ticketing_settings',
    function(
        array $settings,
        array $_POST
    ) {
        // Your code here.
        return $settings;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$settings` Array of settings with values set by user prior to save to database.
- *`array`* `$_POST` Post data array.

## Files

- [src/mt-ticketing-settings.php:93](https://github.com/joedolson/my-tickets/blob/master/src/mt-ticketing-settings.php#L93)
```php
apply_filters( 'mt_ticketing_settings', $settings, $_POST )
```



[← All Hooks](Hooks)
