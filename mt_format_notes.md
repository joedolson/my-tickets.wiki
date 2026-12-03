## Auto-generated Example

```php
add_filter(
   'mt_format_notes',
    function(
        string $value,
        $purchased,
        $id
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
- `$purchased`
- `$id`

## Files

- [src/mt-notifications.php:520](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L520)
```php
apply_filters( 'mt_format_notes', '', $purchased, $id )
```



[← All Hooks](Hooks)
