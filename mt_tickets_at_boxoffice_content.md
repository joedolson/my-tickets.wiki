
Append additional content to the tickets only available at the box office notification.

## Auto-generated Example

```php
add_filter(
   'mt_tickets_at_boxoffice_content',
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

- [src/mt-add-to-cart.php:380](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L380)
```php
apply_filters( 'mt_tickets_at_boxoffice_content', '', $event_id, $registration )
```



[← All Hooks](Hooks)
