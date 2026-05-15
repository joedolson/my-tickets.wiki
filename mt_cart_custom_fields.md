
Filter cart custom fields when generating the shopping cart.

## Auto-generated Example

```php
add_filter(
   'mt_cart_custom_fields',
    function(
        {array} $fields,
        {array} $cart,
        {string} $gateway
    ) {
        // Your code here.
        return $fields;
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$fields` Array of defined custom fields. Initialized as empty array.
- *`{array}`* `$cart` Shopping cart contents.
- *`{string}`* `$gateway` Gateway in use.

## Returns

`{array}` 

## Files

- [src/mt-settings.php:440](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L440)
```php
apply_filters( 'mt_cart_custom_fields', array(), array(), 'tags' )
```

- [src/mt-cart.php:806](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L806)
```php
apply_filters( 'mt_cart_custom_fields', array(), $cart, $gateway )
```



[← All Hooks](Hooks)
