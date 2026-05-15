## Auto-generated Example

```php
add_filter(
   'mt_save_license',
    function(
        string $value,
        $_POST
    ) {
        // Your code here.
        return $value;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$value`
- `$_POST`

## Files

- [src/mt-settings.php:513](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L513)
```php
apply_filters( 'mt_save_license', '', $_POST )
```



[← All Hooks](Hooks)
