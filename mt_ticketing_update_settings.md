
Filter updated settings messages appended to the 'My Tickets: Ticketing Defaults saved' message.

## Auto-generated Example

```php
add_filter(
   'mt_ticketing_update_settings',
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

- *`{string}`* `$messages` Text string with updated settings messages. Default empty string.
- *`{array}`* `$post` Array of settings passed to function.

## Returns

`{string}` 

## Files

- [src/mt-ticketing-settings.php:109](https://github.com/joedolson/my-tickets/blob/master/src/mt-ticketing-settings.php#L109)
```php
apply_filters( 'mt_ticketing_update_settings', '', $post )
```



[← All Hooks](Hooks)
