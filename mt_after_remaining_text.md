
Append text after the 'remaining tickets' text in the cart form.

## Auto-generated Example

```php
add_filter(
   'mt_after_remaining_text',
    function(
        string $remaining,
        int $event_id,
        string $type,
        int $tickets_remaining.,
        bool $type_sales_closed
    ) {
        // Your code here.
        return $remaining;
    },
    10,
    5
);
```

## Parameters

- *`string`* `$remaining` Additional text. Default empty.
- *`int`* `$event_id` Current event ID.
- *`string`* `$type` Ticket type displayed.
- *`int`* `$tickets_remaining.` Number of tickets left.
- *`bool`* `$type_sales_closed` Whether ticket sales are closed.

## Files

- [src/mt-add-to-cart.php:771](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L771)
```php
apply_filters( 'mt_after_remaining_text', '', $event_id, $type, $tickets_remaining, $type_sales_closed )
```



[← All Hooks](Hooks)
