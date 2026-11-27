## Auto-generated Example

```php
add_filter(
   'mt_custom_ticket',
    function(
        string $value,
        $mt_get_ticket_id,
        $mt_get_ticket_method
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
- `$mt_get_ticket_id` Other variable names: `$ticket_id`
- `$mt_get_ticket_method`

## Files

- [src/templates/tickets.php:322](https://github.com/joedolson/my-tickets/blob/master/src/templates/tickets.php#L322)
```php
apply_filters( 'mt_custom_ticket', '', mt_get_ticket_id(), mt_get_ticket_method() )
```

- [src/templates/bulk-tickets.php:358](https://github.com/joedolson/my-tickets/blob/master/src/templates/bulk-tickets.php#L358)
```php
apply_filters( 'mt_custom_ticket', '', $ticket_id, mt_get_ticket_method( $ticket_id ) )
```



[← All Hooks](Hooks)
