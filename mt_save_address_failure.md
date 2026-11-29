## Auto-generated Example

```php
add_filter(
   'mt_save_address_failure',
    function( string $address_not_updated_ ) {
        // Your code here.
        return $address_not_updated_;
    }
);
```

## Parameters

- *`string`* `$address_not_updated_`

## Files

- [src/mt-ajax.php:183](https://github.com/joedolson/my-tickets/blob/master/src/mt-ajax.php#L183)
```php
apply_filters( 'mt_save_address_failure', __( 'Address not updated.', 'my-tickets' ) )
```



[← All Hooks](Hooks)
