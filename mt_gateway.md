## Auto-generated Example

```php
add_filter(
   'mt_gateway',
    function(
        string $value,
        $mt_gateway,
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
- `$mt_gateway`
- `$args`

## Files

- [src/mt-cart.php:1343](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1343)
```php
apply_filters( 'mt_gateway', '', $mt_gateway, $args )
```



[← All Hooks](Hooks)
