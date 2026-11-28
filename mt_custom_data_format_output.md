## Auto-generated Example

```php
add_filter(
   'mt_custom_data_format_output',
    function(
        "<p><strong>$event_title</strong>:<br />$field[title] -,
        $payment_id,
        $name
    ) {
        // Your code here.
        return -;
    },
    10,
    3
);
```

## Parameters

- *`"<p><strong>$event_title</strong>:<br />$field[title]`* `-` $display_value</p>"
- `$payment_id`
- `$name` Other variable names: `$custom_field`

## Files

- [src/mt-fields-api.php:344](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L344)
```php
apply_filters( 'mt_custom_data_format_output', "<p><strong>$event_title</strong>:<br />$field[title] - $display_value</p>", $payment_id, $name )
```

- [src/mt-fields-api.php:390](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L390)
```php
apply_filters( 'mt_custom_data_format_output', "<p><strong>$event_title</strong>:<br />$field[title] - $display_value</p>", $payment_id, $custom_field )
```



[← All Hooks](Hooks)
