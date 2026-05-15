## Auto-generated Example

```php
add_filter(
   'mt_apply_event_discounts',
    function(
        $discounted,
        $event_id,
        $payment_id
    ) {
        // Your code here.
        return $discounted;
    },
    10,
    3
);
```

## Parameters

- `$discounted`
- `$event_id`
- `$payment_id`

## Files

- [src/mt-processing.php:265](https://github.com/joedolson/my-tickets/blob/master/src/mt-processing.php#L265)
```php
apply_filters( 'mt_apply_event_discounts', $discounted, $event_id, $payment_id )
```



[← All Hooks](Hooks)
