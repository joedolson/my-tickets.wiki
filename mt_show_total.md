
Update total paid shown on receipt.

## Auto-generated Example

```php
add_filter(
   'mt_show_total',
    function(
        float $total,
        int $payment_id
    ) {
        // Your code here.
        return $total;
    },
    10,
    2
);
```

## Parameters

- *`float`* `$total` Total combined from ticket cost, shipping, and handling.
- *`int`* `$payment_id` Post Payment ID.

## Files

- [src/mt-templating.php:253](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L253)
```php
apply_filters( 'mt_show_total', $total, $receipt->ID )
```



[← All Hooks](Hooks)
