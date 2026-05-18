
Filter message appended to gateway settings updated notification.

## Auto-generated Example

```php
add_filter(
   'mt_gateway_update_settings',
    function(
        string $messages,
        array $post
    ) {
        // Your code here.
        return $messages;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$messages` HTML output of messages.
- *`array`* `$post` POST data.

## Returns

`string` 

## Files

- [src/mt-gateway-settings.php:69](https://github.com/joedolson/my-tickets/blob/master/src/mt-gateway-settings.php#L69)
```php
apply_filters( 'mt_gateway_update_settings', '', $post )
```



[← All Hooks](Hooks)
