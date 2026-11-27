## Auto-generated Example

```php
add_filter(
   'mt_filter_email_headers',
    function(
        $headers,
        $event
    ) {
        // Your code here.
        return $headers;
    },
    10,
    2
);
```

## Parameters

- `$headers`
- `$event`

## Files

- [src/mt-notifications.php:960](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L960)
```php
apply_filters( 'mt_filter_email_headers', $headers, $event )
```



[← All Hooks](Hooks)
