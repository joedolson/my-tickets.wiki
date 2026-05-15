
Filter messages shown above a transaction that has been confirmed.

## Auto-generated Example

```php
add_filter(
   'mt_confirmed_transaction_before',
    function(
        {string} $message,
        {string} $receipt,
        {array} $purchase,
        {int} $post_id
    ) {
        // Your code here.
        return $message;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$message` Default empty string.
- *`{string}`* `$receipt` Receipt ID.
- *`{array}`* `$purchase` Array of purchased tickets.
- *`{int}`* `$post_id` Payment ID.

## Returns

`{string}` 

## Files

- [src/mt-cart.php:870](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L870)
```php
apply_filters( 'mt_confirmed_transaction_before', '', $receipt, $purchase, $post_id )
```



[← All Hooks](Hooks)
