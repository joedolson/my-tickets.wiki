
Handle custom cart data.

## Auto-generated Example

```php
add_action(
   'mt_handle_custom_cart_data',
    function(
        int $payment,
        array $post
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`int`* `$payment` Payment ID.
- *`array`* `$post` POST data. Sanitized & verified.

## Files

- [src/mt-cart-handler.php:41](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart-handler.php#L41)
```php
do_action( 'mt_handle_custom_cart_data', $payment, $post )
```



[← All Hooks](Hooks)
