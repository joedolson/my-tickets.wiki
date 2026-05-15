
Add payment settings fields.

## Auto-generated Example

```php
add_filter(
   'mt_payment_settings_fields',
    function(
        {string} $fields,
        {array} $options
    ) {
        // Your code here.
        return $fields;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$fields` HTML output of fields.
- *`{array}`* `$options` Saved settings data.

## Returns

`{string}` 

## Files

- [src/mt-payment-settings.php:206](https://github.com/joedolson/my-tickets/blob/master/src/mt-payment-settings.php#L206)
```php
apply_filters( 'mt_payment_settings_fields', '', $options )
```



[← All Hooks](Hooks)
