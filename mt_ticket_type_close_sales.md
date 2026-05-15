
Executed an action when ticket sales are transitioned from open to closed for a specific ticket type.

## Auto-generated Example

```php
add_action(
   'mt_ticket_type_close_sales',
    function(
        {int} $event,
        {string} $type,
        string {string}
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`{int}`* `$event` Event ID.
- *`{string}`* `$type` Ticket type.
- *`string`* `{string}` $closed The string 'type'. Other variable names: `$type`

## Files

- [src/mt-cart.php:1365](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1365)
```php
do_action( 'mt_ticket_type_close_sales', $event, $type, 'type' )
```



[← All Hooks](Hooks)
