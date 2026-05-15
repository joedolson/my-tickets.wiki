## Auto-generated Example

```php
add_filter(
   'mt_paypal_form',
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

- [src/gateways/paypal.php:287](https://github.com/joedolson/my-tickets/blob/master/src/gateways/paypal.php#L287)
```php
apply_filters( 'mt_paypal_form', '', $gateway, $args )
```



[← All Hooks](Hooks)
