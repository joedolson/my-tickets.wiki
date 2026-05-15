
Execute a custom action when saving custom field data.

## Auto-generated Example

```php
add_action(
   'mt_custom_field_saved',
    function(
        {int} $payment_id,
        {int} $event_id,
        {string} $name,
        {array} $sanitized,
        {array} $purchased
    ) {
        // Your code here.
    },
    10,
    5
);
```

## Parameters

- *`{int}`* `$payment_id` Payment ID for this purchase.
- *`{int}`* `$event_id` Event tickets purchased for.
- *`{string}`* `$name` Custom field key being saved.
- *`{array}`* `$sanitized` Data submitted by user post-sanitization.
- *`{array}`* `$purchased` Full purchase data.

## Files

- [src/mt-fields-api.php:307](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L307)
```php
do_action( 'mt_custom_field_saved', $payment_id, $event_id, $name, $data, $purchased )
```



[← All Hooks](Hooks)
