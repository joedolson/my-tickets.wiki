
Filter My Tickets payment settings before saving.

## Auto-generated Example

```php
add_filter(
   'mt_payment_settings',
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

- [src/mt-payment-settings.php:81](https://github.com/joedolson/my-tickets/blob/master/src/mt-payment-settings.php#L81)
```php
apply_filters( 'mt_payment_settings', $settings, $post )
```



[← All Hooks](Hooks)
