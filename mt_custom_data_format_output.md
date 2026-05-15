## Auto-generated Example

```php
add_filter(
   'mt_custom_data_format_output',
    function(
        "<p><strong>$event_title</strong>:<br />$field[title],
        $payment_id,
        $name
    ) {
        // Your code here.
        return />$field[title];
    },
    10,
    3
);
```

## Parameters

- *`"<p><strong>$event_title</strong>:<br`* `/>$field[title]` - $display_value</p>"
- `$payment_id`
- `$name` Other variable names: `$custom_field`

## Files

- [src/mt-fields-api.php:348](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L348)
```php
apply_filters( 'mt_custom_data_format_output', "<p><strong>$event_title</strong>:<br />$field[title] - $display_value</p>", $payment_id, $name )
```

- [src/mt-fields-api.php:394](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L394)
```php
apply_filters( 'mt_custom_data_format_output', "<p><strong>$event_title</strong>:<br />$field[title] - $display_value</p>", $payment_id, $custom_field )
```



[← All Hooks](Hooks)
