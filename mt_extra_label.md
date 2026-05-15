
Add additional labeling appended to ticket type information.

## Auto-generated Example

```php
add_filter(
   'mt_extra_label',
    function(
        {string},
        {int|object} $event,
        {string} $type
    ) {
        // Your code here.
        return {string};
    },
    10,
    3
);
```

## Parameters

- `{string}` $extra_label Default empty string; 'Administrators only' for complimentary tickets. Other variable names: `$extra_label`
- *`{int|object}`* `$event` Event post ID.
- *`{string}`* `$type` Ticket type.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:546](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L546)
```php
apply_filters( 'mt_extra_label', $extra_label, $event_id, $type )
```



[← All Hooks](Hooks)
