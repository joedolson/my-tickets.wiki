
Action run when payment is saved.

## Auto-generated Example

```php
add_action(
   'mt_save_payment_fields',
    function(
        {int} $payment_id,
        {array} $post,
        {array} $purchased
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`{int}`* `$payment_id` Payment post ID.
- *`{array}`* `$post` Array of data passed to function.
- *`{array}`* `$purchased` Array of ticket purchase data from cart.

## Files

- [src/mt-cart-handler.php:160](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart-handler.php#L160)
```php
do_action( 'mt_save_payment_fields', $payment_id, $post, $purchased )
```

- [src/mt-cpt.php:715](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L715)
```php
do_action( 'mt_save_payment_fields', $id, $_POST, $purchased )
```



[← All Hooks](Hooks)
