
Filter additional content inside the mt_cart_total container..

## Auto-generated Example

```php
add_filter(
   'mt_cart_total_content',
    function(
        string $content,
        string $current_gate,
        array $cart
    ) {
        // Your code here.
        return $content;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$content` HTML content. Default empty string.
- *`string`* `$current_gate` Active gateway.
- *`array`* `$cart` Cart contents.

## Files

- [src/mt-cart.php:911](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L911)
```php
apply_filters( 'mt_cart_total_content', '', $current_gate, $cart )
```



[← All Hooks](Hooks)
