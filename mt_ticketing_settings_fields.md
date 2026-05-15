
Insert additional settings fields at top of global ticketing options.

## Auto-generated Example

```php
add_filter(
   'mt_ticketing_settings_fields',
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

- *`{string}`* `$fields` HTML output of settings fields. Default empty.
- *`{array}`* `$options` Array of option keys and values.

## Returns

`{string}` 

## Files

- [src/mt-ticketing-settings.php:148](https://github.com/joedolson/my-tickets/blob/master/src/mt-ticketing-settings.php#L148)
```php
apply_filters( 'mt_ticketing_settings_fields', '', $options )
```



[← All Hooks](Hooks)
