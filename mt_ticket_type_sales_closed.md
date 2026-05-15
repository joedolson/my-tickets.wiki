
Filter whether a ticket type that has closed will be shown for an event.

## Auto-generated Example

```php
add_filter(
   'mt_ticket_type_sales_closed',
    function(
        {string},
        {int} $event_id
    ) {
        // Your code here.
        return {string};
    },
    10,
    2
);
```

## Parameters

- `{string}` $show_closed 'hide' or 'show'. Other variable names: `$show_closed`
- *`{int}`* `$event_id` ID for currently displayed post.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:608](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L608)
```php
apply_filters( 'mt_ticket_type_sales_closed', $show_closed, $event_id )
```



[← All Hooks](Hooks)
