## Auto-generated Example

```php
add_filter(
   'mt_format_array',
    function(
        string $value,
        string $tickets,
        $ticket_array,
        $id,
        string $email
    ) {
        // Your code here.
        return $value;
    },
    10,
    5
);
```

## Parameters

- *`string`* `$value`
- *`string`* `$tickets` Other variable names: `$ticket_ids`, `$purchase`, `$address`, `$transaction`
- `$ticket_array` Other variable names: `$array_keys`, `$purchased`, `$address`, `$transaction_data`
- `$id`
- *`string`* `$email`

## Files

- [src/mt-notifications.php:471](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L471)
```php
apply_filters( 'mt_format_array', '', 'tickets', $ticket_array, $id, 'email' )
```

- [src/mt-notifications.php:472](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L472)
```php
apply_filters( 'mt_format_array', '', 'ticket_ids', array_keys( $ticket_array ), $id, 'email' )
```

- [src/mt-notifications.php:495](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L495)
```php
apply_filters( 'mt_format_array', '', 'purchase', $purchased, $id, 'email' )
```

- [src/mt-notifications.php:505](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L505)
```php
apply_filters( 'mt_format_array', '', 'address', $address, $id, 'email' )
```

- [src/mt-notifications.php:506](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L506)
```php
apply_filters( 'mt_format_array', '', 'transaction', $transaction_data, $id, 'email' )
```



[← All Hooks](Hooks)
