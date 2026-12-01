
Filter the status types for ticket notifications.

## Auto-generated Example

```php
add_filter(
   'mt_status_types',
    function( array $status_types ) {
        // Your code here.
        return $status_types;
    }
);
```

## Parameters

- *`array`* `$status_types` Array of status types.

## Files

- [src/mt-settings.php:387](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L387)
```php
apply_filters( 'mt_status_types', $status_types )
```



[← All Hooks](Hooks)
