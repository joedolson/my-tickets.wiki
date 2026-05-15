## Auto-generated Example

```php
add_filter(
   'mt_custom_ticket_format_output',
    function(
        $added_value.$sep,
        $payment_id,
        $name
    ) {
        // Your code here.
        return $added_value.$sep;
    },
    10,
    3
);
```

## Parameters

- `$added_value.$sep`
- `$payment_id`
- `$name`

## Files

- [src/mt-fields-api.php:88](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L88)
```php
apply_filters( 'mt_custom_ticket_format_output', $added_value . $sep, $payment_id, $name )
```



[← All Hooks](Hooks)
