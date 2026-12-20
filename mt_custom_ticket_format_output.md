
Filter the formatted output for a custom ticket field.

## Auto-generated Example

```php
add_filter(
   'mt_custom_ticket_format_output',
    function(
        string $output,
        int $payment_id,
        string $name
    ) {
        // Your code here.
        return $output;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$output` Formatted output.
- *`int`* `$payment_id` Payment ID.
- *`string`* `$name` Field name.

## Returns

`string` 

## Files

- [src/mt-fields-api.php:99](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L99)
```php
apply_filters( 'mt_custom_ticket_format_output', $added_value . $sep, $payment_id, $name )
```



[← All Hooks](Hooks)
