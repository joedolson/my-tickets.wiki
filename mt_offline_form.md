## Auto-generated Example

```php
add_filter(
   'mt_offline_form',
    function(
        string $value,
        $gateway,
        $args
    ) {
        // Your code here.
        return $value;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$value`
- `$gateway`
- `$args`

## Files

- [src/gateways/offline.php:108](https://github.com/joedolson/my-tickets/blob/master/src/gateways/offline.php#L108)
```php
apply_filters( 'mt_offline_form', '', $gateway, $args )
```



[← All Hooks](Hooks)
