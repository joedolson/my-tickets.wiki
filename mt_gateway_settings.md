
Filter My Tickets gateway settings before saving.

## Auto-generated Example

```php
add_filter(
   'mt_gateway_settings',
    function(
        array $settings,
        array $post
    ) {
        // Your code here.
        return $settings;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$settings` Settings after changes provided by admin but before saving.
- *`array`* `$post` $_POST data.

## Returns

`array` 

## Files

- [src/mt-gateway-settings.php:52](https://github.com/joedolson/my-tickets/blob/master/src/mt-gateway-settings.php#L52)
```php
apply_filters( 'mt_gateway_settings', $settings, $post )
```



[← All Hooks](Hooks)
