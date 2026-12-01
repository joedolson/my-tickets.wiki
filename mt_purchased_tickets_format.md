## Auto-generated Example

```php
add_filter(
   'mt_purchased_tickets_format',
    function(
        string $_1_s,
        $is_html,
        $event
    ) {
        // Your code here.
        return $_1_s;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$_1_s` Other variable names: `$_1_s____2_s____3_s`
- `$is_html`
- `$event`

## Files

- [src/mt-notifications.php:228](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L228)
```php
apply_filters( 'mt_purchased_tickets_format', '%1$s', $is_html, $event )
```

- [src/mt-notifications.php:230](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L230)
```php
apply_filters( 'mt_purchased_tickets_format', '%1$s - %2$s @ %3$s', $is_html, $event )
```



[← All Hooks](Hooks)
