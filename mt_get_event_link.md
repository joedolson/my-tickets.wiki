
Filter the link to a ticketed event.

## Auto-generated Example

```php
add_filter(
   'mt_get_event_link',
    function(
        {string} $url,
        {int} $event_id
    ) {
        // Your code here.
        return $url;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$url` Event permalink.
- *`{int}`* `$event_id` Event Post ID.

## Returns

`{string}` 

## Files

- [src/mt-notifications.php:118](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L118)
```php
apply_filters( 'mt_get_event_link', $url, $event_id )
```



[← All Hooks](Hooks)
