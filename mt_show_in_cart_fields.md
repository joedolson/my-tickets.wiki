
Show custom fields associated with individual cart items.

## Auto-generated Example

```php
add_filter(
   'mt_show_in_cart_fields',
    function(
        {string} $fields,
        {int} $event_id,
        {int|bool} $payment,
        {string} $type,
        {int} $count,
        {string}
    ) {
        // Your code here.
        return $fields;
    },
    10,
    6
);
```

## Parameters

- *`{string}`* `$fields` HTML output of displayed fields. Default empty.
- *`{int}`* `$event_id` The event currently displayed.
- *`{int|bool}`* `$payment` The payment ID if available.
- *`{string}`* `$type` The current ticket type.
- *`{int}`* `$count` Number of tickets purchased of this type. May change dynamically.
- `{string}` $format Whether we're in the cart or confirmation view. Other variable names: `$format`

## Returns

`{string}` 

## Files

- [src/mt-cart.php:1089](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1089)
```php
apply_filters( 'mt_show_in_cart_fields', '', $event_id, $payment, $type, $count, $format )
```



[← All Hooks](Hooks)
