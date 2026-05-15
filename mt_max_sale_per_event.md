
Filter maximum sale per event. Limits number of tickets that can be purchased at a time.

## Auto-generated Example

```php
add_filter(
   'mt_max_sale_per_event',
    function( {bool} $max_limit ) {
        // Your code here.
        return $max_limit;
    }
);
```

## Parameters

- *`{bool}`* `$max_limit` Default false.

## Returns

`{bool|int}` Number of tickets that can be purchased at once or false.

## Files

- [src/mt-add-to-cart.php:660](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L660)
```php
apply_filters( 'mt_max_sale_per_event', false )
```

- [src/mt-cart.php:1049](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1049)
```php
apply_filters( 'mt_max_sale_per_event', false )
```



[← All Hooks](Hooks)
