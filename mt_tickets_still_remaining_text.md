
Filter the text used to indicate that tickets are remaining after sales have closed.

## Auto-generated Example

```php
add_filter(
   'mt_tickets_still_remaining_text',
    function(
        string $remaining_string,
        int $tickets_remaining,
        int $event_id
    ) {
        // Your code here.
        return $remaining_string;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$remaining_string` Default text.
- *`int`* `$tickets_remaining` Number of tickets remaining.
- *`int`* `$event_id` Event ID.

## Files

- [src/mt-add-to-cart.php:1012](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L1012)
```php
apply_filters( 'mt_tickets_still_remaining_text', $remaining_string, $tickets_remaining, $event_id )
```



[← All Hooks](Hooks)
