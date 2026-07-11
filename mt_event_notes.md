## Auto-generated Example

```php
add_filter(
   'mt_event_notes',
    function(
        $notes,
        $payment_id,
        $event_id
    ) {
        // Your code here.
        return $notes;
    },
    10,
    3
);
```

## Parameters

- `$notes`
- `$payment_id`
- `$event_id`

## Files

- [src/mt-notifications.php:776](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L776)
```php
apply_filters( 'mt_event_notes', $notes, $payment_id, $event_id )
```



[← All Hooks](Hooks)
