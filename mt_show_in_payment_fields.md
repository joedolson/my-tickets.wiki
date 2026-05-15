
Append custom field data at end of the payment information sidebar, inside the 'Custom Field Data' section.

## Auto-generated Example

```php
add_filter(
   'mt_show_in_payment_fields',
    function(
        {string} $other_data,
        {int} $post_id
    ) {
        // Your code here.
        return $other_data;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$other_data` HTML output. Default empty string.
- *`{int}`* `$post_id` Current post/payment ID.

## Files

- [src/mt-cpt.php:375](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L375)
```php
apply_filters( 'mt_show_in_payment_fields', '', $post_id )
```



[← All Hooks](Hooks)
