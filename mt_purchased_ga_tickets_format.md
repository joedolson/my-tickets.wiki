## Auto-generated Example

```php
add_filter(
   'mt_purchased_ga_tickets_format',
    function(
        string $_1_s____2_s,
        $is_html,
        $event
    ) {
        // Your code here.
        return $_1_s____2_s;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$_1_s____2_s`
- `$is_html`
- `$event`

## Files

- [src/mt-notifications.php:226](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L226)
```php
apply_filters( 'mt_purchased_ga_tickets_format', '%1$s - %2$s', $is_html, $event )
```



[← All Hooks](Hooks)
