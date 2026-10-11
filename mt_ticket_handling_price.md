
Filter the amount charged for ticket handling on a particular event.

## Auto-generated Example

```php
add_filter(
   'mt_ticket_handling_price',
    function(
        string $ticket_handling,
        int|object $event,
        string $type
    ) {
        // Your code here.
        return $ticket_handling;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$ticket_handling` Handling price from settings.
- *`int|object`* `$event` Event post ID.
- *`string`* `$type` Ticket type.

## Files

- [src/mt-add-to-cart.php:564](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L564)
```php
apply_filters( 'mt_ticket_handling_price', $options['mt_ticket_handling'], $event_id, $type )
```

- [src/mt-add-to-cart.php:1087](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L1087)
```php
apply_filters( 'mt_ticket_handling_price', $options['mt_ticket_handling'], $event, $type )
```



[← All Hooks](Hooks)
