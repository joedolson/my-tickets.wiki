
Filter the notification for when ticket sales will close.

## Auto-generated Example

```php
add_filter(
   'mt_ticket_sales_close_text',
    function(
        {string} $sales_close_text,
        {int} $event
    ) {
        // Your code here.
        return $sales_close_text;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$sales_close_text` Original notice.
- *`{int}`* `$event` Event ID.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:1182](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L1182)
```php
apply_filters( 'mt_ticket_sales_close_text', $sales_close_text, $event )
```



[← All Hooks](Hooks)
