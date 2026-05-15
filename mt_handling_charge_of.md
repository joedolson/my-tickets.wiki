## Auto-generated Example

```php
add_filter(
   'mt_handling_charge_of',
    function( $sprintf_my-tickets_mt_money_format ) {
        // Your code here.
        return $sprintf_my-tickets_mt_money_format;
    }
);
```

## Parameters

- `$sprintf_my-tickets_mt_money_format`

## Files

- [src/mt-notifications.php:210](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L210)
```php
apply_filters( 'mt_handling_charge_of', sprintf( __( '(Per-ticket handling charge of %s)', 'my-tickets' ), mt_money_format( $handling ) ) )
```



[← All Hooks](Hooks)
