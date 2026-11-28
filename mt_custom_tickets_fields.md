## Auto-generated Example

```php
add_filter(
   'mt_custom_tickets_fields',
    function(
        string $value,
        $event_id,
        $payment_id,
        $sep
    ) {
        // Your code here.
        return $value;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$value`
- `$event_id`
- `$payment_id`
- `$sep`

## Files

- [src/mt-notifications.php:231](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L231)
```php
apply_filters( 'mt_custom_tickets_fields', '', $event_id, $payment_id, $sep )
```



[← All Hooks](Hooks)
