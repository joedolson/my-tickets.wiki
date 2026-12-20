
Customize the display of a custom field.

## Auto-generated Example

```php
add_filter(
   'mt_custom_display_field',
    function(
        string $output_html.,
        mixed $data,
        string $name
    ) {
        // Your code here.
        return $output_html.;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$output_html.` Default empty string.
- *`mixed`* `$data` Saved data from post meta.
- *`string`* `$name` Field name array key.

## Returns

`string` 

## Files

- [src/mt-fields-api.php:345](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L345)
```php
apply_filters( 'mt_custom_display_field', '', $data, $name )
```

- [src/mt-fields-api.php:391](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L391)
```php
apply_filters( 'mt_custom_display_field', '', $data, $name )
```



[← All Hooks](Hooks)
