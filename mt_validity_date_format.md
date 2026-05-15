
PHP Date format string used for the date general admission tickets are valid until.

## Auto-generated Example

```php
add_filter(
   'mt_validity_date_format',
    function(
        {string} $format,
        {array} $event_data
    ) {
        // Your code here.
        return $format;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$format` Default format from WordPress date_format option.
- *`{array}`* `$event_data` Saved data about this event.

## Returns

`{string}` 

## Files

- [src/mt-templating.php:1081](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L1081)
```php
apply_filters( 'mt_validity_date_format', $format, $event_data )
```



[← All Hooks](Hooks)
