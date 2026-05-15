
Purchase is now completed.

## Auto-generated Example

```php
add_action(
   'mt_purchase_completed',
    function(
        {int} $post_id,
        {string} $link,
        {array} $purchase
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`{int}`* `$post_id` Payment ID.
- *`{string}`* `$link` Receipt link.
- *`{array}`* `$purchase` Array of purchase information.

## Files

- [src/mt-cart.php:894](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L894)
```php
do_action( 'mt_purchase_completed', $post_id, $link, $purchase )
```



[← All Hooks](Hooks)
