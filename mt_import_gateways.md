
Internal use only: register an additional payment gateway for My Tickets.

## Auto-generated Example

```php
add_filter(
   'mt_import_gateways',
    function( {array} ) {
        // Your code here.
        return {array};
    }
);
```

## Parameters

- `{array}` Associative array of strings identifying the gateway's loading file without the .php extension. Other variable names: `$mt_import_gateways`

## Returns

`{array}` 

## Files

- [src/my-tickets.php:167](https://github.com/joedolson/my-tickets/blob/master/src/my-tickets.php#L167)
```php
apply_filters( 'mt_import_gateways', mt_import_gateways() )
```



[← All Hooks](Hooks)
