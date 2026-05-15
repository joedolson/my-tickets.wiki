## Auto-generated Example

```php
add_filter(
   'mc_event_registration',
    function(
        string $value,
        $post_id,
        $data,
        string $admin
    ) {
        // Your code here.
        return $value;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$value`
- `$post_id`
- `$data`
- *`string`* `$admin`

## Files

- [src/mt-processing.php:142](https://github.com/joedolson/my-tickets/blob/master/src/mt-processing.php#L142)
```php
apply_filters( 'mc_event_registration', '', $post_id, $data, 'admin' )
```



[← All Hooks](Hooks)
