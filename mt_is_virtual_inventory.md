
Filter whether a particular event uses virtual inventory. Return 'virtual' to use the virtual inventory, 'actual' to use completed purchases only.

## Auto-generated Example

```php
add_filter(
   'mt_is_virtual_inventory',
    function(
        {string},
        {int} $event_id
    ) {
        // Your code here.
        return {string};
    },
    10,
    2
);
```

## Parameters

- `{string}` $mt_inventory 'actual' or 'virtual'. Other variable names: `$mt_inventory`
- *`{int}`* `$event_id` Event ID.

## Returns

`{string}` 

## Files

- [src/mt-cart-handler.php:348](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart-handler.php#L348)
```php
apply_filters( 'mt_is_virtual_inventory', $options['mt_inventory'], $event_id )
```



[← All Hooks](Hooks)
