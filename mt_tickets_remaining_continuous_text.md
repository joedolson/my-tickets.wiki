
Filter tickets remaining text for continuously sold events.

## Auto-generated Example

```php
add_filter(
   'mt_tickets_remaining_continuous_text',
    function(
        {string} $remaining_continuous_text,
        {int} $event_id
    ) {
        // Your code here.
        return $remaining_continuous_text;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$remaining_continuous_text` Default text.
- *`{int}`* `$event_id` Event ID.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:857](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L857)
```php
apply_filters( 'mt_tickets_remaining_continuous_text', $remaining_continuous_text, $event_id )
```



[← All Hooks](Hooks)
