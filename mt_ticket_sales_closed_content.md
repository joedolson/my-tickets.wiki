
Append additional content to the ticket sales closed notification.

## Auto-generated Example

```php
add_filter(
   'mt_ticket_sales_closed_content',
    function(
        {string} $output,
        {int} $event_id,
        {array} $registration
    ) {
        // Your code here.
        return $output;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$output` HTML output; default empty string.
- *`{int}`* `$event_id`
- *`{array}`* `$registration` Registration data for event.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:364](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L364)
```php
apply_filters( 'mt_ticket_sales_closed_content', '', $event_id, $registration )
```



[← All Hooks](Hooks)
