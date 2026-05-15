
Filter gateway settings fields.

## Auto-generated Example

```php
add_filter(
   'mt_setup_gateways',
    function( {array} $gateways ) {
        // Your code here.
        return $gateways;
    }
);
```

## Parameters

- *`{array}`* `$gateways` Array holding custom fields relevant to each payment gateway.

## Files

- [src/my-tickets.php:551](https://github.com/joedolson/my-tickets/blob/master/src/my-tickets.php#L551)
```php
apply_filters( 'mt_setup_gateways', $gateways )
```



[← All Hooks](Hooks)
