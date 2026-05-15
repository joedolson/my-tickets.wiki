
Take action when a payment is completed successfully.

## Auto-generated Example

```php
add_action(
   'mt_successful_payment',
    function(
        {int} $payment_id,
        {string} $response,
        {array} $data,
        {array} $post
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- *`{int}`* `$payment_id` Payment ID.
- *`{string}`* `$response` Response confirmation from gateway.
- *`{array}`* `$data` Data sent from gateway.
- *`{array}`* `$post` Posted data from gateway.

## Files

- [src/mt-payment.php:77](https://github.com/joedolson/my-tickets/blob/master/src/mt-payment.php#L77)
```php
do_action( 'mt_successful_payment', $payment_id, $response, $data, $post )
```



[← All Hooks](Hooks)
