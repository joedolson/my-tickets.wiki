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

- [src/mt-notifications.php:194](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L194)
```php
apply_filters( 'mt_ticket_type_label', ucfirst( str_replace( '-', ' ', $type ) ) )
```



[← All Hooks](Hooks)
