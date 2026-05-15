## Auto-generated Example

```php
add_filter(
   'mt_ticket_validity_expiration_date',
    function(
        string $_strong_expires___strong___s,
        $event_data
    ) {
        // Your code here.
        return $_strong_expires___strong___s;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$_strong_expires___strong___s`
- `$event_data`

## Files

- [src/mt-templating.php:1094](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L1094)
```php
apply_filters( 'mt_ticket_validity_expiration_date', __( '<strong>Expires:</strong> %s', 'my-tickets' ), $event_data )
```



[← All Hooks](Hooks)
