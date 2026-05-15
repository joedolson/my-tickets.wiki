
Filter message appended to settings updated notification.

## Auto-generated Example

```php
add_filter(
   'mt_payment_update_settings',
    function(
        {string} $messages,
        {array} $post
    ) {
        // Your code here.
        return $messages;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$messages` HTML output of messages.
- *`{array}`* `$post` POST data.

## Returns

`{string}` 

## Files

- [src/mt-payment-settings.php:94](https://github.com/joedolson/my-tickets/blob/master/src/mt-payment-settings.php#L94)
```php
apply_filters( 'mt_payment_update_settings', '', $post )
```



[← All Hooks](Hooks)
