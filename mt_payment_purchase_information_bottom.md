
Append data at the bottom of the payment information sidebar.

## Auto-generated Example

```php
add_filter(
   'mt_payment_purchase_information_bottom',
    function(
        {string} $top,
        {int} $post_id
    ) {
        // Your code here.
        return $top;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$top` HTML output. Default empty string.
- *`{int}`* `$post_id` Current post/payment ID.

## Files

- [src/mt-cpt.php:392](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L392)
```php
apply_filters( 'mt_payment_purchase_information_bottom', '', $post_id )
```



[← All Hooks](Hooks)
