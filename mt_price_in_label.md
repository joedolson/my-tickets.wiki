
Filter whether the price should be shown in the label or as an aria-described field after the input.

## Auto-generated Example

```php
add_filter(
   'mt_price_in_label',
    function(
        {false} $price_in_label,
        {int} $event_id
    ) {
        // Your code here.
        return $price_in_label;
    },
    10,
    2
);
```

## Parameters

- *`{false}`* `$price_in_label` Default false.
- *`{int}`* `$event_id` Event ID.

## Returns

`{bool}` 

## Files

- [src/mt-add-to-cart.php:794](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L794)
```php
apply_filters( 'mt_price_in_label', false, $event_id )
```



[← All Hooks](Hooks)
