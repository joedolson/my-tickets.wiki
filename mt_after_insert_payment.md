
Action immediately after new payment post is created.

## Auto-generated Example

```php
add_action(
   'mt_after_insert_payment',
    function(
        {int} $payment_id,
        {array} $post
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`{int}`* `$payment_id` Payment post ID.
- *`{array}`* `$post` Array of data passed to function.

## Files

- [src/mt-cart-handler.php:109](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart-handler.php#L109)
```php
do_action( 'mt_after_insert_payment', $payment_id, $post )
```



[← All Hooks](Hooks)
