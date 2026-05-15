
Append additional content to the tickets sold out notification.

## Auto-generated Example

```php
add_filter(
   'mt_tickets_soldout_content',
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

- [src/mt-add-to-cart.php:401](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L401)
```php
apply_filters( 'mt_tickets_soldout_content', '', $event_id, $registration )
```



[← All Hooks](Hooks)
