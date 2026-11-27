
Filter for adding custom content to the ticket.

## Auto-generated Example

```php
add_filter(
   'mt_custom_ticket',
    function(
        string $content,
        int $ticket_id,
        $string_ticket_method_the_method_of_the_ticket
    ) {
        // Your code here.
        return $content;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$content` The default content (empty).
- *`int`* `$ticket_id` The ID of the ticket.
- `$string_ticket_method_the_method_of_the_ticket` Other variable names: `$mt_get_ticket_method`

## Files

- [src/templates/tickets.php:332](https://github.com/joedolson/my-tickets/blob/master/src/templates/tickets.php#L332)
```php
apply_filters( 'mt_custom_ticket', '', mt_get_ticket_id(), mt_get_ticket_method() )
```

- [src/templates/bulk-tickets.php:358](https://github.com/joedolson/my-tickets/blob/master/src/templates/bulk-tickets.php#L358)
```php
apply_filters( 'mt_custom_ticket', '', $ticket_id, mt_get_ticket_method( $ticket_id ) )
```



[← All Hooks](Hooks)
