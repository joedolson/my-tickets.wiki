
Filter the virtual inventory array.

## Auto-generated Example

```php
add_filter(
   'mt_virtual_inventory',
    function(
        {array} $virtual_inventory,
        {int} $event_id,
        {array} $registration
    ) {
        // Your code here.
        return $virtual_inventory;
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$virtual_inventory` Contents of the virtual inventory.
- *`{int}`* `$event_id` Current Event ID.
- *`{array}`* `$registration` Event registration configuration.

## Returns

`{array}` 

## Files

- [src/mt-cart-handler.php:363](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart-handler.php#L363)
```php
apply_filters( 'mt_virtual_inventory', $virtual_inventory, $event_id, $registration )
```



[← All Hooks](Hooks)
