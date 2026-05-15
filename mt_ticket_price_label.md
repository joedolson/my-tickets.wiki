
Filter the displayed ticket price.

## Auto-generated Example

```php
add_filter(
   'mt_ticket_price_label',
    function(
        {string} $price,
        {string|float} $original_price,
        {string|float} $ticket_handling
    ) {
        // Your code here.
        return $price;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$price` Formatted price.
- *`{string|float}`* `$original_price` Unformatted price.
- *`{string|float}`* `$ticket_handling` Ticket handling charge amount.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:576](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L576)
```php
apply_filters( 'mt_ticket_price_label', $price, $ticket_type['price'], $ticket_handling )
```



[← All Hooks](Hooks)
