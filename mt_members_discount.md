## Auto-generated Example

```php
add_filter(
   'mt_members_discount',
    function(
        $discount,
        $event_id,
        $payment_id
    ) {
        // Your code here.
        return $discount;
    },
    10,
    3
);
```

## Parameters

- `$discount`
- `$event_id`
- `$payment_id`

## Files

- [src/mt-processing.php:260](https://github.com/joedolson/my-tickets/blob/master/src/mt-processing.php#L260)
```php
apply_filters( 'mt_members_discount', $discount, $event_id, $payment_id )
```



[← All Hooks](Hooks)
