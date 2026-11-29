## Auto-generated Example

```php
add_action(
   'mt_event_sold_out',
    function(
        $event_id,
        $registration,
        string $soldout
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- `$event_id`
- `$registration`
- *`string`* `$soldout`

## Files

- [src/mt-add-to-cart.php:406](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L406)
```php
do_action( 'mt_event_sold_out', $event_id, $registration, 'soldout' )
```



[← All Hooks](Hooks)
