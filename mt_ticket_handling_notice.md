
Filter the string used to notify users about per-ticket handling charges.

## Auto-generated Example

```php
add_filter(
   'mt_ticket_handling_notice',
    function(
        {string} $handling_string,
        {string} $handling_charge
    ) {
        // Your code here.
        return $handling_string;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$handling_string` Original notice.
- *`{string}`* `$handling_charge` Amount charged before formatting.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:1111](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L1111)
```php
apply_filters( 'mt_ticket_handling_notice', sprintf( $handling_string, $money_formatted ), $options['mt_ticket_handling'] )
```



[← All Hooks](Hooks)
