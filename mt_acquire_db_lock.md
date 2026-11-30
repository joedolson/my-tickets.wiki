
Filter the result of a database advisory lock acquisition.

## Auto-generated Example

```php
add_filter(
   'mt_acquire_db_lock',
    function(
        bool $acquired,
        string $lock_name,
        int $timeout
    ) {
        // Your code here.
        return $acquired;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$acquired` Whether lock was acquired.
- *`string`* `$lock_name` Lock name.
- *`int`* `$timeout` Timeout used in seconds.

## Returns

`bool` 

## Files

- [src/mt-cart-handler.php:447](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart-handler.php#L447)
```php
apply_filters( 'mt_acquire_db_lock', $acquired, $lock_name, $timeout )
```



[← All Hooks](Hooks)
