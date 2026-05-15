
Filter the ticket total text.

## Auto-generated Example

```php
add_filter(
   'mt_cart_ticket_total_text',
    function(
        string string,
        string $current_gate
    ) {
        // Your code here.
        return string;
    },
    10,
    2
);
```

## Parameters

- *`string`* `string` $text Ticket total text. Default 'Ticket Total:'. Other variable names: `$ticket_total_`
- *`string`* `$current_gate` Active gateway.

## Files

- [src/mt-cart.php:839](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L839)
```php
apply_filters( 'mt_cart_ticket_total_text', __( 'Ticket Total:', 'my-tickets' ), $current_gate )
```



[← All Hooks](Hooks)
