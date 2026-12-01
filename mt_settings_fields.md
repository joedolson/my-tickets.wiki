
Filter the ticket purchase message settings fields.

## Auto-generated Example

```php
add_filter(
   'mt_settings_fields',
    function(
        string $fields,
        array $options
    ) {
        // Your code here.
        return $fields;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$fields` The HTML output of the settings fields.
- *`array`* `$options` The current options array.

## Files

- [src/mt-settings.php:354](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L354)
```php
apply_filters( 'mt_settings_fields', '', $options )
```



[← All Hooks](Hooks)
