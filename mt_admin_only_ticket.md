
Set a ticket type as only available to administrators. Return true to hide ticket types from the public.

## Auto-generated Example

```php
add_filter(
   'mt_admin_only_ticket',
    function(
        {false} $admin_only,
        {string} $type
    ) {
        // Your code here.
        return $admin_only;
    },
    10,
    2
);
```

## Parameters

- *`{false}`* `$admin_only` False to indicate a ticket type is available to the public.
- *`{string}`* `$type` Ticket type key.

## Returns

`{bool}` 

## Files

- [src/mt-add-to-cart.php:964](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L964)
```php
apply_filters( 'mt_admin_only_ticket', false, $type )
```



[← All Hooks](Hooks)
