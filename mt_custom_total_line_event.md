## Auto-generated Example

```php
add_filter(
   'mt_custom_total_line_event',
    function(
        string $value,
        $event_id
    ) {
        // Your code here.
        return $value;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$value`
- `$event_id`

## Files

- [src/mt-reports.php:384](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L384)
```php
apply_filters( 'mt_custom_total_line_event', '', $event_id )
```



[← All Hooks](Hooks)
