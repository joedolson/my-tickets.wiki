
Filter the default ticket input value. Sets the default number of tickets to order.

## Auto-generated Example

```php
add_filter(
   'mt_cart_default_value',
    function(
        string {int},
        {string} $type
    ) {
        // Your code here.
        return {int};
    },
    10,
    2
);
```

## Parameters

- *`string`* `{int}` $value Default numeric value. Default '0'. Other variable names: `$0`
- *`{string}`* `$type` Ticket type displayed.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:587](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L587)
```php
apply_filters( 'mt_cart_default_value', '0', $type )
```



[← All Hooks](Hooks)
