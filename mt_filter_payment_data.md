
Filter payment data before saving results into database and sending notifications.

## Auto-generated Example

```php
add_filter(
   'mt_filter_payment_data',
    function(
        {array} $data,
        {array} $post
    ) {
        // Your code here.
        return $data;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$data` Payment Details.
- *`{array}`* `$post` Data sent to My Tickets from payment gateway.

## Returns

`{array}` 

## Files

- [src/mt-payment.php:32](https://github.com/joedolson/my-tickets/blob/master/src/mt-payment.php#L32)
```php
apply_filters( 'mt_filter_payment_data', $data, $post )
```



[← All Hooks](Hooks)
