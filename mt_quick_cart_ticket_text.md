## Auto-generated Example

```php
add_filter(
   'mt_quick_cart_ticket_text',
    function( $sprintf_span_class_mt_qc_tickets_>_tickets_span> ) {
        // Your code here.
        return $sprintf_span_class_mt_qc_tickets_>_tickets_span>;
    }
);
```

## Parameters

- `$sprintf_span_class_mt_qc_tickets_>_tickets_span>`

## Files

- [src/mt-shortcodes.php:31](https://github.com/joedolson/my-tickets/blob/master/src/mt-shortcodes.php#L31)
```php
apply_filters( 'mt_quick_cart_ticket_text', sprintf( _n( '%s ticket', '%s tickets', $tickets, 'my-tickets' ), "<span class='mt_qc_tickets'>$tickets</span>" ) )
```



[← All Hooks](Hooks)
