
Filter the result of a database advisory lock release.

## Auto-generated Example

```php
add_filter(
   'mt_release_db_lock',
    function(
        bool $released,
        string $lock_name
    ) {
        // Your code here.
        return $released;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$released` Whether lock was released.
- *`string`* `$lock_name` Lock name.

## Returns

`bool` 

## Files

- [src/mt-cart-handler.php:522](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart-handler.php#L522)
```php
apply_filters( 'mt_release_db_lock', $released, $lock_name )
```



[← All Hooks](Hooks)
