
Filter the number of remaining tickets that trigger automatic closing of online ticket sales.

## Auto-generated Example

```php
add_filter(
   'mt_custom_event_limit',
    function(
        {int} $limit,
        {int} $event_id,
        {array} $remaining
    ) {
        // Your code here.
        return $limit;
    },
    10,
    3
);
```

## Parameters

- *`{int}`* `$limit` Number of tickets that cause an event to be sold out.
- *`{int}`* `$event_id` Event ID.
- *`{array}`* `$remaining` Array of information about the number of tickets remaining.

## Returns

`{int}` 

## Files

- [src/mt-add-to-cart.php:1055](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L1055)
```php
apply_filters( 'mt_custom_event_limit', $limit, $event_id, $remaining )
```



[← All Hooks](Hooks)
