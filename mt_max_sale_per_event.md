
Filter maximum sale per event. Limits number of tickets that can be purchased at a time.

## Auto-generated Example

```php
add_filter(
   'mt_max_sale_per_event',
    function( bool|int $max_limit ) {
        // Your code here.
        return $max_limit;
    }
);
```

## Parameters

- *`bool|int`* `$max_limit` Default false. Return false or integer.

## Files

- [src/mt-cart.php:1154](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1154)
```php
apply_filters( 'mt_max_sale_per_event', false )
```

- [src/mt-add-to-cart.php:653](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L653)
```php
apply_filters( 'mt_max_sale_per_event', false )
```



[← All Hooks](Hooks)
