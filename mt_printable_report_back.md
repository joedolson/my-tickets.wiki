## Auto-generated Example

```php
add_filter(
   'mt_printable_report_back',
    function( 'admin.php?page=mt-reports&mt-event-report='.$report_type.'&event_id='.$event_id ) {
        // Your code here.
        return 'admin.php?page=mt-reports&mt-event-report='.$report_type.'&event_id='.$event_id;
    }
);
```

## Parameters

- `'admin.php?page=mt-reports&mt-event-report='.$report_type.'&event_id='.$event_id`

## Files

- [src/mt-reports.php:87](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L87)
```php
apply_filters( 'mt_printable_report_back', 'admin.php?page=mt-reports&mt-event-report=' . $report_type . '&event_id=' . $event_id )
```



[← All Hooks](Hooks)
