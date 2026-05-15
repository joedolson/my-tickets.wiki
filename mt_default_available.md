
Filter default number of tickets considered available under General Admission. General Admission uses a floating value of available tickets, so there's no real limit; this value does limit the number of tickets that can be purchased at once, however.

## Auto-generated Example

```php
add_filter(
   'mt_default_available',
    function(
        int $default_available,
        array $registration
    ) {
        // Your code here.
        return $default_available;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$default_available` Number of tickets available.
- *`array`* `$registration` Ticketing rules for this event.

## Files

- [src/mt-add-to-cart.php:180](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L180)
```php
apply_filters( 'mt_default_available', 100, $registration )
```



[← All Hooks](Hooks)
