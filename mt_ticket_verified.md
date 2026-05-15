## Auto-generated Example

```php
add_action(
   'mt_ticket_verified',
    function(
        $verified,
        $is_used,
        $payment_id,
        $ticket_id
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- `$verified`
- `$is_used`
- `$payment_id`
- `$ticket_id`

## Files

- [src/mt-templating.php:1035](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L1035)
```php
do_action( 'mt_ticket_verified', $verified, $is_used, $payment_id, $ticket_id )
```



[← All Hooks](Hooks)
