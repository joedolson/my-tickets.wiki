
Filter when online ticket sales should close based on availability. Default 0; sales close when sold out.

## Auto-generated Example

```php
add_filter(
   'mt_tickets_close_value',
    function(
        {int} $tickets_close_value,
        {int} $event_id,
        {array} $tickets_data
    ) {
        // Your code here.
        return $tickets_close_value;
    },
    10,
    3
);
```

## Parameters

- *`{int}`* `$tickets_close_value` Number of tickets remaining that triggers sold out condition.
- *`{int}`* `$event_id` Event ID.
- *`{array}`* `$tickets_data` Data about sold and available tickets.

## Returns

`{int}` 

## Files

- [src/mt-add-to-cart.php:159](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L159)
```php
apply_filters( 'mt_tickets_close_value', 0, $event_id, $tickets_data )
```



[← All Hooks](Hooks)
