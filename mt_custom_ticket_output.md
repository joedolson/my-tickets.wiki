## Auto-generated Example

```php
add_filter(
   'mt_custom_ticket_output',
    function(
        $ticket_output,
        $payment_id,
        $sep
    ) {
        // Your code here.
        return $ticket_output;
    },
    10,
    3
);
```

## Parameters

- `$ticket_output`
- `$payment_id`
- `$sep`

## Files

- [src/mt-notifications.php:375](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L375)
```php
apply_filters( 'mt_custom_ticket_output', $ticket_output, $payment_id, $sep )
```



[← All Hooks](Hooks)
