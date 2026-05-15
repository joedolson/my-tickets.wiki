## Auto-generated Example

```php
add_filter(
   'mt_generate_ticket_id',
    function(
        $hash,
        $args
    ) {
        // Your code here.
        return $hash;
    },
    10,
    2
);
```

## Parameters

- `$hash`
- `$args`

## Files

- [src/mt-cart-handler.php:553](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart-handler.php#L553)
```php
apply_filters( 'mt_generate_ticket_id', $hash, $args )
```



[← All Hooks](Hooks)
