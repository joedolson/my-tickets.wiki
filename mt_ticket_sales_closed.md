
Executed an action when ticket sales are transitioned from open to closed.

## Auto-generated Example

```php
add_action(
   'mt_ticket_sales_closed',
    function(
        {int} $event,
        {array} $options,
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
- *`{array}`* `$options` Registration options array for this event.
- *`string`* `{string}` $closed The string 'closed'. Other variable names: `$closed`

## Files

- [src/mt-cart.php:1313](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1313)
```php
do_action( 'mt_ticket_sales_closed', $event, $options, 'closed' )
```



[← All Hooks](Hooks)
