## Auto-generated Example

```php
add_filter(
   'mt_ticketing_availability',
    function(
        $mt_ticketing,
        $types
    ) {
        // Your code here.
        return $mt_ticketing;
    },
    10,
    2
);
```

## Parameters

- `$mt_ticketing`
- `$types`

## Files

- [src/mt-cart.php:224](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L224)
```php
apply_filters( 'mt_ticketing_availability', $options['mt_ticketing'], $types )
```



[← All Hooks](Hooks)
