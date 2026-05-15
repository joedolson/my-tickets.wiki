
Filter the ticket type label shown on tickets.

## Auto-generated Example

```php
add_filter(
   'mt_ticket_type',
    function(
        {string} $label,
        {string} $type
    ) {
        // Your code here.
        return $label;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$label` Label defined from settings.
- *`{string}`* `$type` Ticket type key.

## Returns

`{string}` 

## Files

- [src/mt-templating.php:710](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L710)
```php
apply_filters( 'mt_ticket_type', $label, $type )
```



[← All Hooks](Hooks)
