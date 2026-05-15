
Filter the length of time data is stored. (Shopping carts, unique IDs).

## Auto-generated Example

```php
add_filter(
   'mt_expiration_window',
    function( {int} $time ) {
        // Your code here.
        return $time;
    }
);
```

## Parameters

- *`{int}`* `$time` Number of seconds before data will expire. Default WEEK_IN_SECONDS.

## Returns

`{int}` 

## Files

- [src/includes/data-utilities.php:437](https://github.com/joedolson/my-tickets/blob/master/src/includes/data-utilities.php#L437)
```php
apply_filters( 'mt_expiration_window', $return )
```



[← All Hooks](Hooks)
