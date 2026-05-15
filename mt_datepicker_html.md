
Filter the My Tickets datepicker output.

## Auto-generated Example

```php
add_filter(
   'mt_datepicker_html',
    function(
        {string} $output,
        {array} $args
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$output` Default datepicker output.
- *`{array}`* `$args` Datepicker setup arguments.

## Returns

`{string}` 

## Files

- [src/mt-settings.php:750](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L750)
```php
apply_filters( 'mt_datepicker_html', $output, $args )
```



[← All Hooks](Hooks)
