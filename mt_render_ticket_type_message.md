## Auto-generated Example

```php
add_filter(
   'mt_render_ticket_type_message',
    function(
        string $_p_class__ticket_type_message_____return____p_,
        $type
    ) {
        // Your code here.
        return $_p_class__ticket_type_message_____return____p_;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$_p_class__ticket_type_message_____return____p_`
- `$type`

## Files

- [src/mt-cart.php:258](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L258)
```php
apply_filters( 'mt_render_ticket_type_message', "<p class='ticket-type-message'>" . $return . '</p>', $type )
```



[← All Hooks](Hooks)
