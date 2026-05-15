## Auto-generated Example

```php
add_filter(
   'mt_cannot_send_by_email_text',
    function( string $tickets_for_this_event_cannot_be_sent_by_mail_ ) {
        // Your code here.
        return $tickets_for_this_event_cannot_be_sent_by_mail_;
    }
);
```

## Parameters

- *`string`* `$tickets_for_this_event_cannot_be_sent_by_mail_`

## Files

- [src/mt-add-to-cart.php:294](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L294)
```php
apply_filters( 'mt_cannot_send_by_email_text', __( 'Tickets for this event cannot be sent by mail.', 'my-tickets' ) )
```



[← All Hooks](Hooks)
