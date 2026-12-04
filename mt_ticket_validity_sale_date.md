## Auto-generated Example

```php
add_filter(
   'mt_ticket_validity_sale_date',
    function(
        string $_strong_purchased___strong___s,
        $event_data
    ) {
        // Your code here.
        return $_strong_purchased___strong___s;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$_strong_purchased___strong___s`
- `$event_data`

## Files

- [src/mt-templating.php:1111](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L1111)
```php
apply_filters( 'mt_ticket_validity_sale_date', __( '<strong>Purchased:</strong> %s', 'my-tickets' ), $event_data )
```



[← All Hooks](Hooks)
