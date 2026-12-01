
Filter the message displayed to customers after handling a purchase. Output should be text only.

## Auto-generated Example

```php
add_filter(
   'mt_response_messages',
    function(
        string $message,
        string $response_code,
        int|false $payment_id
    ) {
        // Your code here.
        return $message;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$message` Message from the payment gateway explaining the response.
- *`string`* `$response_code` Reason provided by the payment gateway associated with the response.
- *`int|false`* `$payment_id` Post ID for the handled payment.

## Files

- [src/mt-cart.php:100](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L100)
```php
apply_filters( 'mt_response_messages', $message, $response_code, $payment_id )
```



[← All Hooks](Hooks)
