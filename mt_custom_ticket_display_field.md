## Auto-generated Example

```php
add_filter(
   'mt_custom_ticket_display_field',
    function(
        string $value,
        $data,
        $name,
        $payment_id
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
- `$data`
- `$name`
- `$payment_id`

## Files

- [src/mt-fields-api.php:73](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L73)
```php
apply_filters( 'mt_custom_ticket_display_field', '', $data, $name, $payment_id )
```



[← All Hooks](Hooks)
