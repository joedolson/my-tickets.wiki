## Auto-generated Example

```php
add_filter(
   'mt_ticket_type_label',
    function( $ucfirst ) {
        // Your code here.
        return $ucfirst;
    }
);
```

## Parameters

- `$ucfirst`

## Files

- [src/mt-notifications.php:198](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L198)
```php
apply_filters( 'mt_ticket_type_label', ucfirst( str_replace( '-', ' ', $type ) ) )
```



[← All Hooks](Hooks)
