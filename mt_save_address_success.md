## Auto-generated Example

```php
add_filter(
   'mt_save_address_success',
    function( string $address_updated_ ) {
        // Your code here.
        return $address_updated_;
    }
);
```

## Parameters

- *`string`* `$address_updated_`

## Files

- [src/mt-ajax.php:184](https://github.com/joedolson/my-tickets/blob/master/src/mt-ajax.php#L184)
```php
apply_filters( 'mt_save_address_success', __( 'Address updated.', 'my-tickets' ) )
```



[← All Hooks](Hooks)
