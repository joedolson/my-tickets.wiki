
Filter cart custom fields when generating template tags.

## Auto-generated Example

```php
add_filter(
   'mt_cart_custom_fields',
    function(
        array $fields,
        array $empty,
        string $context
    ) {
        // Your code here.
        return $fields;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$fields` Array of defined custom fields. Initialized as empty array.
- *`array`* `$empty` Empty array; not used in this context.
- *`string`* `$context` Rendering context.

## Returns

`array` 

## Files

- [src/mt-cart.php:895](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L895)
```php
apply_filters( 'mt_cart_custom_fields', array(), $cart, $gateway )
```

- [src/mt-settings.php:472](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L472)
```php
apply_filters( 'mt_cart_custom_fields', array(), array(), 'tags' )
```



[← All Hooks](Hooks)
